# RTP Audio Handling

## Audio Format

The bridge operates on G.711 mulaw (PCMU), the standard telephony codec used by virtually all PBX systems including Asterisk/VICIdial.

| Parameter | Value |
|-----------|-------|
| Codec | G.711 mulaw (PCMU, RTP payload type 0) |
| Sample rate | 8000 Hz |
| Bit depth | 8 bits per sample (companded from 14-bit linear PCM) |
| Frame duration | 20ms |
| Samples per frame | 160 |
| Bytes per RTP payload | 160 |
| RTP header size | 12 bytes |
| Total packet size | 172 bytes (160 payload + 12 header) |
| Packets per second | 50 |
| Bandwidth | ~68.8 kbps per direction (including RTP headers) |

## Why G.711 Mulaw

G.711 mulaw is the native codec for North American telephony systems. Every Asterisk installation supports it. Every VICIdial deployment uses it. By operating in mulaw natively:

- **No transcoding**: The bridge never converts between codecs. Asterisk sends mulaw, the bridge forwards mulaw to the AI worker, and the AI worker's TTS generates mulaw directly. Zero quality loss from codec conversion.
- **No sample rate conversion**: 8000 Hz throughout the entire pipeline. No upsampling to 16kHz for STT (modern STT engines accept 8kHz natively) and no downsampling of TTS output.
- **Minimal CPU**: Mulaw encoding/decoding is a table lookup, not a mathematical transform. This is why a single VM can handle 50+ concurrent calls — the audio processing is trivially cheap.

## Bidirectional Audio Flow

### Inbound: Caller Audio to AI Worker

```
Asterisk                  Bridge                    AI Worker
   │                        │                          │
   │──RTP packet (mulaw)──►│                          │
   │                        │  1. Strip RTP header     │
   │                        │  2. Extract 160-byte     │
   │                        │     mulaw payload        │
   │                        │  3. Base64 encode        │
   │                        │  4. Wrap in Twilio       │
   │                        │     "media" event        │
   │                        │──WebSocket "media"──────►│
   │                        │                          │  STT processes audio
   │                        │                          │
```

**Timing**: This path adds approximately 1-2ms of processing latency (base64 encoding + WebSocket framing). The inbound audio arrives at the AI worker within 5-10ms of leaving Asterisk.

**Packet loss handling**: If an RTP packet is lost in transit (UDP is unreliable), the bridge does not attempt retransmission. The STT engine is designed to handle occasional packet loss gracefully — a single missing 20ms frame (0.02 seconds of audio) does not significantly affect transcription accuracy.

### Outbound: AI Audio to Caller

```
AI Worker                  Bridge                    Asterisk
   │                        │                          │
   │──WebSocket "media"───►│                          │
   │  (base64 mulaw chunk)  │  1. Base64 decode        │
   │                        │  2. Append to buffer     │
   │                        │  3. If buffer < 800B:    │
   │                        │     wait (pre-buffering) │
   │                        │  4. If buffer >= 800B:   │
   │                        │     start pacing loop    │
   │                        │                          │
   │                        │  ┌─PACING LOOP──────┐   │
   │                        │  │ Take 160 bytes    │   │
   │                        │  │ Add RTP header    │   │
   │                        │  │ Set seq, ts, ssrc │   │
   │                        │  │ Send UDP packet ──┼──►│
   │                        │  │ Wait 20ms         │   │
   │                        │  │ Repeat            │   │
   │                        │  └───────────────────┘   │
   │                        │                          │  Plays audio to caller
```

The outbound path is more complex because it must transform variable-rate WebSocket data into fixed-rate RTP packets. The AI worker generates TTS audio in bursts — a sentence might arrive as a single 5,000-byte chunk, or as several smaller chunks with irregular timing. The bridge must smooth this into a steady stream of 160-byte packets at exactly 20ms intervals.

## Pre-Buffering

The first 800 bytes (100ms) of each TTS response are buffered before the bridge begins sending RTP packets. This pre-buffer serves two purposes:

1. **Absorbs TTS jitter**: TTS engines have variable time-to-first-byte. The initial audio chunk might arrive quickly, but the second chunk might be delayed as the TTS engine processes the next phoneme. Pre-buffering provides a 100ms cushion so the pacing loop always has data available.

2. **Prevents false starts**: If the bridge started sending RTP immediately upon receiving the first byte of TTS audio, and then the TTS engine stalled for 50ms before sending the next chunk, the caller would hear a brief click or silence — the RTP stream would have a gap. Pre-buffering eliminates this by ensuring enough audio is available to maintain continuous playback.

**Why 800 bytes (100ms)?** This value was determined empirically. Less than 50ms of pre-buffer resulted in occasional gaps during TTS stalls. More than 200ms added perceptible delay to the start of AI responses. 100ms strikes the balance — inaudible startup delay, reliable continuous playback.

## RTP Packet Pacing

Once the pre-buffer threshold is met, the bridge sends RTP packets at 20ms intervals. This pacing is critical:

- **Too fast**: Asterisk's jitter buffer overflows. Audio sounds distorted or Asterisk drops packets, causing choppy playback.
- **Too slow**: Gaps between packets cause audible silence. The caller hears the AI speaking in bursts rather than continuously.
- **Just right**: 20ms intervals match the real-time telephony rate. Asterisk receives packets at exactly the rate it expects, and playback is smooth.

The pacing mechanism uses high-resolution timers rather than `sleep(20ms)` calls. Sleep-based pacing is unreliable because operating system scheduling can cause the thread to sleep for 22ms or 25ms instead of 20ms, leading to cumulative drift. Timer-based pacing compensates for any overshoot on one interval by shortening the next, maintaining an average of exactly 20ms per packet over time.

## Sequence Numbering and Timestamps

Each RTP packet carries two counters that Asterisk uses to maintain audio continuity:

### Sequence Number
- 16-bit unsigned integer, starts at a random value
- Increments by 1 for each packet sent
- Wraps from 65535 to 0
- Asterisk uses sequence numbers to detect packet loss and reorder out-of-sequence packets

### Timestamp
- 32-bit unsigned integer, starts at a random value
- Increments by 160 for each packet (160 samples at 8000 Hz = 20ms)
- Wraps at 2^32
- Asterisk uses timestamps to schedule audio playback at the correct rate

### SSRC (Synchronization Source)
- 32-bit random identifier, constant for the duration of a call
- Identifies the audio stream. If the bridge restarts mid-call (which it should not), a new SSRC tells Asterisk to reset its jitter buffer.

**Continuity during barge-in**: When barge-in occurs and the bridge stops sending TTS audio, the sequence number and timestamp counters are preserved. When the next TTS response begins, packets resume with the next expected sequence number. This prevents Asterisk from interpreting the gap as packet loss and requesting retransmission (RTCP NACK).

## Barge-In Handling

Barge-in occurs when the caller speaks while the AI is still talking. The bridge supports instant barge-in:

1. AI worker detects caller speech during TTS playback (via concurrent STT processing of inbound audio)
2. AI worker sends a `clear` event over WebSocket
3. Bridge immediately:
   - Stops the RTP pacing loop
   - Discards all buffered outbound audio
   - Stops sending RTP packets
4. Caller's voice is now the only audio flowing (inbound RTP → AI worker)
5. AI worker processes the interruption and generates a new response
6. New TTS audio arrives → pre-buffer → pacing loop resumes

The total barge-in response time (from caller speaking to AI audio stopping) is determined primarily by the STT engine's detection speed, not the bridge. The bridge's contribution to barge-in latency is under 5ms — it takes one event loop iteration to process the `clear` event and stop the pacing loop.

## Recording Integration

The recording module taps into the RTP engine to capture audio without affecting the real-time audio path:

- **Inbound audio**: Each RTP payload received from Asterisk is written to the left channel of a WAV buffer in addition to being forwarded to the AI worker.
- **Outbound audio**: Each RTP payload sent to Asterisk is written to the right channel of the WAV buffer.
- **Synchronization**: Both channels use the same time base (derived from RTP timestamps), ensuring the recording is properly aligned even when one party is silent.
- **Non-blocking**: Recording writes go to an in-memory buffer that is flushed to disk asynchronously. The real-time audio path is never blocked by disk I/O.

## Edge Cases

### One-Way Audio
If Asterisk's RTP address in the SDP is behind NAT, the advertised address may be unreachable. The bridge handles this by noting the source address of the first inbound RTP packet and using that address for outbound packets, regardless of what the SDP advertised. This is known as "symmetric RTP" or "RTP latching."

### Silence Suppression
Some Asterisk configurations enable silence suppression (Comfort Noise, RFC 3389). When the caller is silent, Asterisk stops sending RTP packets entirely and sends a single CN packet instead. The bridge treats CN packets as silence and continues forwarding empty media events to the AI worker so the STT engine can track silence duration for turn detection.

### DTMF
DTMF tones (keypad presses) can arrive as in-band audio (within the mulaw stream) or out-of-band (RFC 2833 telephone-event RTP packets). The bridge passes in-band DTMF as regular audio to the AI worker. Out-of-band DTMF events are detected by payload type and can be forwarded as metadata events if the AI worker needs to process keypad input.
