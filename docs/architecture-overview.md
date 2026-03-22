# Architecture Overview

## System Components

The SIP bridge consists of five modules that work together to bridge telephony audio to an AI voice processing worker.

```
┌──────────────────────────────────────────────────────────────────────┐
│                         SIP BRIDGE                                   │
│                                                                      │
│  ┌────────────────────┐    ┌────────────────────┐                   │
│  │  SIP Registration  │    │   Call Handler      │                   │
│  │  Module            │    │                     │                   │
│  │                    │    │  INVITE → 200 OK    │                   │
│  │  REGISTER ↔ 200 OK│    │  SDP negotiation    │                   │
│  │  OPTIONS keepalive │    │  BYE handling       │                   │
│  └────────────────────┘    └─────────┬──────────┘                   │
│                                      │                               │
│                            ┌─────────▼──────────┐                   │
│                            │    RTP Engine       │                   │
│                            │                     │                   │
│                            │  mulaw 8kHz         │                   │
│                            │  20ms frames        │                   │
│                            │  160 bytes/packet   │                   │
│                            │  Bidirectional      │                   │
│                            └─────────┬──────────┘                   │
│                                      │                               │
│  ┌────────────────────┐    ┌─────────▼──────────┐                   │
│  │  Recording Module  │◄───│  WebSocket Bridge   │                   │
│  │                    │    │                     │                   │
│  │  Dual-channel WAV  │    │  Twilio-compatible  │                   │
│  │  Cloud upload      │    │  media events       │                   │
│  └────────────────────┘    └─────────┬──────────┘                   │
│                                      │                               │
└──────────────────────────────────────┼───────────────────────────────┘
                                       │ WebSocket
                                       ▼
                            ┌──────────────────────┐
                            │   AI Voice Worker     │
                            │                       │
                            │   STT → LLM → TTS    │
                            │   (Unchanged from     │
                            │    Twilio pipeline)   │
                            └──────────────────────┘
```

## Module Details

### 1. SIP Registration Module

The registration module establishes the bridge's identity on the client's Asterisk PBX. It sends a SIP REGISTER request with the configured extension credentials, receives a `401 Unauthorized` challenge, computes a digest authentication response, and re-sends the REGISTER. Upon receiving `200 OK`, the bridge is registered and will receive calls routed to that extension.

**Key behaviors:**
- **Re-registration**: SIP registrations expire. The bridge re-registers before expiry to maintain its presence on the PBX. The expiry interval is negotiated in the REGISTER response.
- **OPTIONS keepalive**: Some Asterisk configurations send periodic SIP OPTIONS requests to verify the extension is still alive. The bridge responds with `200 OK` to prevent the PBX from marking the extension as unreachable.
- **Authentication**: Standard SIP digest authentication (RFC 2617). The bridge stores the extension number and password, computes MD5-based digest responses to challenges.
- **Multiple registrations**: For multi-client deployments, the bridge maintains separate registration contexts per client PBX. Each client's Asterisk sees its own registered extension.

### 2. Call Handler

When VICIdial routes a call to the AI extension, Asterisk sends a SIP INVITE to the bridge. The call handler processes this INVITE and establishes the call.

**Call setup flow:**
1. Receive SIP INVITE with SDP (Session Description Protocol) offer
2. Parse SDP to extract: Asterisk's RTP IP address, RTP port, and offered codecs
3. Verify G.711 mulaw (PCMU, payload type 0) is among the offered codecs
4. Allocate a local UDP port for RTP
5. Send `200 OK` with SDP answer containing the bridge's RTP IP and port
6. Receive ACK from Asterisk — call is now established
7. Start RTP engine and WebSocket bridge for this call

**Call teardown:**
- **Normal hangup**: Asterisk sends SIP BYE when the call ends (caller hangs up or VICIdial disconnects). Bridge responds with `200 OK`, stops RTP, closes WebSocket.
- **AI-initiated hangup**: AI worker sends a hangup signal over WebSocket. Bridge sends SIP BYE to Asterisk, stops RTP.
- **Transfer signal**: AI worker determines the caller should be transferred to a human agent. Bridge signals the call center's API to perform the transfer, then disconnects from the call.

**Duplicate INVITE handling**: VICIdial can send multiple SIP INVITEs for the same call when multiple remote agents share the same extension number. The bridge deduplicates by SIP Call-ID header, processing only the first INVITE for each unique call and responding `486 Busy Here` to duplicates.

### 3. RTP Engine

The RTP engine handles bidirectional audio between Asterisk and the AI worker. It operates on raw G.711 mulaw audio — the native telephony codec — with no transcoding.

**Audio parameters:**
- Codec: G.711 mulaw (PCMU)
- Sample rate: 8000 Hz
- Frame duration: 20ms
- Payload size: 160 bytes per RTP packet
- Packets per second: 50

**Inbound audio (caller → AI):**
1. Receive RTP packet from Asterisk on the allocated UDP port
2. Strip RTP header (12 bytes), extract mulaw payload
3. Base64-encode the payload
4. Package as a Twilio-compatible `media` event with sequence number
5. Send over WebSocket to the AI worker

**Outbound audio (AI → caller):**
1. Receive base64-encoded mulaw audio from AI worker via WebSocket
2. Decode base64 to raw bytes
3. Buffer incoming audio (pre-buffer first 800 bytes / 100ms)
4. Chunk into 160-byte segments
5. Add RTP header with correct sequence number, timestamp, and SSRC
6. Send UDP packet to Asterisk's RTP address and port
7. Pace at 20ms intervals to match real-time telephony rate

**Barge-in support**: When the AI worker signals that the caller has interrupted (barge-in), the RTP engine immediately stops sending outbound TTS audio. Any buffered audio is discarded. This provides instant interruption response — the caller does not hear the AI continue speaking after they have started talking.

See [RTP Handling](rtp-handling.md) for detailed analysis of jitter management, sequence numbering, and pacing.

### 4. WebSocket Bridge

The WebSocket bridge is the compatibility layer that allows existing AI voice workers to operate without modification. It translates between RTP/SIP events and the Twilio Media Streams WebSocket protocol.

**Protocol events sent to AI worker:**

| Event | When | Data |
|-------|------|------|
| `connected` | WebSocket opens | Protocol version |
| `start` | Call begins | Stream SID, call SID, account SID, caller info, media format |
| `media` | Every 20ms | Base64-encoded mulaw audio, sequence number, timestamp |
| `stop` | Call ends | (empty) |

**Events received from AI worker:**

| Event | When | Data |
|-------|------|------|
| `media` | AI has audio to play | Base64-encoded mulaw audio |
| `clear` | Barge-in / interruption | Clears outbound audio buffer |
| `hangup` | AI decides to end call | Bridge sends SIP BYE |
| `transfer` | AI decides to transfer | Bridge signals call center |

**Why Twilio compatibility matters**: The AI voice worker was originally built for Twilio Media Streams. By having the bridge emit identical events, the worker cannot distinguish between a Twilio-sourced call and a bridge-sourced call. This means:
- No forking of the AI worker codebase
- Same worker handles both Twilio and direct SIP calls simultaneously
- A/B testing between transport methods is trivial
- Rollback to Twilio requires zero code changes — just route calls differently

### 5. Recording Module

The recording module captures call audio for quality assurance, compliance, and training data.

**Recording format:**
- Dual-channel WAV: caller audio on the left channel, AI audio on the right channel
- Sample rate: 8000 Hz (native telephony rate, no upsampling)
- Encoding: 16-bit PCM (mulaw decoded to linear PCM for WAV compatibility)

**Recording flow:**
1. When a call starts, the recording module begins capturing both inbound (caller) and outbound (AI) audio streams
2. Audio is written to a local WAV file during the call
3. When the call ends, the WAV file is finalized with correct headers
4. The recording is uploaded to cloud storage (R2/S3) via the post-call processing pipeline
5. Local file is deleted after successful upload

**Dual-channel separation**: Each RTP packet is tagged as inbound or outbound based on direction. Inbound packets are written to the left channel, outbound to the right channel. Timestamps ensure both channels remain synchronized even when one party is silent.

## Data Flow: A Single Call

Here is the complete sequence of events for one call, from VICIdial routing to post-call processing:

```
1.  VICIdial agent answers call → VICIdial routes to AI extension
2.  Asterisk sends SIP INVITE to bridge
3.  Bridge parses SDP, allocates RTP port
4.  Bridge sends 200 OK with SDP answer
5.  Asterisk sends ACK — call is established
6.  Bridge opens WebSocket to AI worker
7.  Bridge sends "connected" event
8.  Bridge sends "start" event with call metadata

    ┌─── CALL LOOP (repeats for duration of call) ───┐
    │                                                   │
    │  9.  Asterisk sends RTP packet (caller audio)     │
    │  10. Bridge base64-encodes, sends as WS "media"   │
    │  11. AI worker processes: STT → LLM → TTS         │
    │  12. AI worker sends TTS audio as WS "media"      │
    │  13. Bridge decodes, buffers, sends as RTP         │
    │  14. Asterisk plays audio to caller                │
    │                                                   │
    └───────────────────────────────────────────────────┘

15. Call ends:
    a. Caller hangs up → Asterisk sends SIP BYE → bridge responds 200 OK
       OR
    b. AI decides to hang up → sends WS "hangup" → bridge sends SIP BYE
       OR
    c. AI decides to transfer → sends WS "transfer" → bridge signals VICIdial

16. Bridge sends "stop" event to AI worker
17. WebSocket closes
18. Recording module finalizes WAV file
19. Recording uploaded to cloud storage
20. Post-call processing: transcript extraction, lead data, billing
```

## Protocol Stack

The bridge operates across three protocol layers:

```
┌─────────────────────────────────────────────┐
│            Application Layer                 │
│  Twilio-compatible WebSocket events          │
│  (connected, start, media, stop, hangup)     │
├─────────────────────────────────────────────┤
│            Signaling Layer                   │
│  SIP (RFC 3261)                              │
│  REGISTER, INVITE, BYE, OPTIONS, ACK        │
│  UDP transport (typically port 5060)         │
├─────────────────────────────────────────────┤
│            Media Layer                       │
│  RTP (RFC 3550)                              │
│  G.711 mulaw payload (RFC 3551)              │
│  UDP transport (dynamic ports)               │
└─────────────────────────────────────────────┘
```

## Threading Model

The bridge uses a hybrid concurrency model:

- **Async I/O (event loop)**: SIP signaling, WebSocket communication, call management, recording upload. These operations are I/O-bound and benefit from non-blocking execution.
- **Dedicated thread: RTP receive**: RTP packets arrive every 20ms. Using async UDP receive introduces the risk of event loop contention — if the loop is busy processing a WebSocket message or SIP transaction, RTP packets queue up and may be dropped by the OS socket buffer. A dedicated thread with a blocking `recvfrom()` call guarantees packets are read immediately upon arrival.
- **Paced sender: RTP transmit**: Outbound RTP packets must be sent at exactly 20ms intervals. A pacing mechanism (timer-based, not sleep-based) ensures consistent packet spacing regardless of how quickly the AI worker generates audio.

This hybrid model ensures that the latency-critical RTP path is never blocked by application-level processing, while the less time-sensitive signaling and control paths benefit from the simpler programming model of async I/O.

## Scaling Considerations

**Vertical scaling**: A single GCP e2-standard-2 instance (2 vCPU, 8GB RAM) handles 50+ concurrent calls. The bottleneck is CPU for RTP processing — each concurrent call requires one RTP receive thread and continuous packet pacing on the send side.

**Horizontal scaling**: For higher concurrency, run multiple bridge instances. Each instance registers with a different extension number on the same or different PBX. VICIdial's agent routing distributes calls across extensions automatically — the same mechanism it uses to distribute calls across human agents.

**Multi-client**: A single bridge process can maintain registrations on multiple Asterisk servers simultaneously, each with separate credentials and call handling contexts. Calls from different clients are isolated at the SIP session level.
