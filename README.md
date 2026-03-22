# Eliminating Twilio: Direct SIP Bridge Architecture for Voice AI

**How we reduced voice AI latency by 90ms and eliminated $0.0105/min in relay costs.**

---

## The Problem

Cloud voice AI platforms — Vapi, Retell, Bland, and custom-built solutions — share a common architectural weakness: they route audio through intermediary relay services like Twilio. The typical call path looks like this:

```
VICIdial → Asterisk → SIP Trunk → Twilio → Media Streams WebSocket → AI Worker
```

Every hop in this chain adds latency and cost. Twilio alone adds three separate charges just to relay audio:

| Twilio Component | Cost per Minute |
|-----------------|-----------------|
| SIP Inbound | $0.004 |
| Media Streams | $0.004 |
| Recording | $0.0025 |
| **Total relay overhead** | **$0.0105** |

For a BPO processing 100,000 minutes per month, that is $1,050/month — just for the privilege of having Twilio sit between your PBX and your AI. The AI processing itself (STT, LLM, TTS) costs the same regardless of transport.

Beyond cost, Twilio adds approximately 90ms of round-trip latency. In voice conversations, humans begin noticing delays around 500ms. When your AI voice pipeline already consumes 250-350ms for speech-to-text, language model inference, and text-to-speech, an additional 90ms from the relay layer can push total response time above the threshold where conversations start feeling unnatural and robotic.

For call centers running VICIdial with hundreds of concurrent agents — where AI handles the first 60-90 seconds of qualification before transferring to a human closer — this latency difference is the gap between a caller staying on the line and hanging up.

## The Solution

A SIP bridge that registers directly on the call center's Asterisk PBX as a standard phone extension. From VICIdial's perspective, the AI is just another agent sitting at a desk with a headset. Audio flows via RTP directly between the PBX and the AI processing stack — no Twilio, no intermediary, no relay cost.

```
TRADITIONAL (with Twilio):

  VICIdial → Asterisk → SIP Trunk → Twilio → Media Streams WS → AI Worker
                                     ↑
                          +$0.0105/min, +90ms latency


DIRECT (SIP Bridge):

  VICIdial → Asterisk → SIP Extension → RTP → AI Bridge → AI Worker
                                         ↑
                              $0 relay cost, sub-500ms total response latency
```

The bridge handles SIP registration, RTP audio encoding/decoding, and presents a Twilio-compatible WebSocket interface to the AI worker. This last detail is critical: the AI processing worker does not need any modifications. It believes it is communicating with Twilio. The bridge is a drop-in transport replacement.

## Architecture at a Glance

The system consists of five core modules:

1. **SIP Registration Module** — Registers as a SIP extension on the client's Asterisk server. Handles digest authentication, periodic re-registration, and keepalive via OPTIONS responses. The PBX sees the bridge as a standard SIP phone.

2. **Call Handler** — Receives SIP INVITE when VICIdial routes a call to the AI extension. Negotiates SDP, selects G.711 mulaw codec, and responds with 200 OK containing RTP parameters.

3. **RTP Engine** — Bidirectional mulaw audio at 8000 Hz sample rate, 20ms frames (160 bytes per payload). Receives caller audio from Asterisk, sends AI-generated audio back. Handles sequence numbering, timestamp management, and jitter pre-buffering.

4. **WebSocket Bridge** — Connects to the AI worker using a Twilio-compatible WebSocket protocol. Translates between RTP packets and the WebSocket media event format. This is the compatibility layer that makes the AI worker transport-agnostic.

5. **Recording Module** — Dual-channel WAV recording (caller on left, AI on right) with precise timestamps. Recordings are uploaded to cloud storage after the call ends.

## Production Results

This architecture is live in production, processing thousands of calls for BPO clients running VICIdial.

| Metric | Direct SIP Bridge | Via Twilio Relay |
|--------|-------------------|------------------|
| Total response latency | Sub-500ms | 600-800ms |
| Relay cost per minute | $0.00 | $0.0105 |
| Latency improvement | — | ~90ms saved |
| Concurrent calls per VM | 50+ | N/A (Twilio-managed) |
| Client onboarding time | ~10 minutes | Hours to days |

The bridge runs on a GCP e2-standard-2 instance. Client onboarding requires three steps: the client creates a SIP extension in VICIdial admin (identical to adding a human agent), shares the extension credentials and server IP, and we update the bridge configuration. No SIP trunks, no dial plan changes, no IP ACL debugging.

## Key Design Decisions

### Twilio-Compatible WebSocket Protocol

The most important architectural decision was making the bridge speak Twilio's WebSocket protocol. The AI processing worker — which handles STT, LLM inference, and TTS — receives `connected`, `start`, and `media` events in the exact format Twilio Media Streams uses. It sends audio back in the same base64-encoded mulaw format.

This means:
- Zero changes to the AI worker when switching from Twilio to direct SIP
- The same AI worker handles both Twilio-sourced calls and bridge-sourced calls simultaneously
- Rollback to Twilio is instant — just route calls back through the SIP trunk

### RTP Threading Model

The bridge uses async I/O for SIP signaling and WebSocket communication, but a dedicated thread for RTP receive. This is deliberate: RTP packets arrive every 20ms, and any delay in reading from the UDP socket causes packet loss that manifests as choppy caller audio. A blocking socket read in a dedicated thread guarantees no packets are missed, even when the async event loop is busy processing WebSocket messages or SIP transactions.

### Pre-Buffering for Jitter Absorption

TTS engines generate audio in variable-sized chunks with inconsistent timing. If the bridge forwards these chunks to Asterisk as RTP packets immediately upon receipt, the uneven pacing causes audible artifacts — clicks, pops, or brief silences between phrases.

The bridge buffers the first 800 bytes (100ms) of each TTS response before beginning RTP transmission. After that initial buffer fills, packets flow at a steady 20ms cadence. This absorbs the initial jitter from TTS generation without adding perceptible delay.

### Registration-Based Authentication

Rather than configuring SIP trunks (which requires dial plan changes, codec negotiation, and bilateral IP whitelisting), the bridge registers as a standard SIP extension. This is the same mechanism a softphone or physical desk phone uses. VICIdial administrators add the AI agent exactly like they would add a human agent — no PBX expertise required.

### Dual-Channel Recording

Call recordings capture the caller and AI on separate audio channels. This serves two purposes: quality assurance (reviewers can isolate what each party said) and training data (clean AI-only audio can be used to evaluate TTS quality without caller bleed).

## Documentation

| Document | Description |
|----------|-------------|
| [Why We Built It](docs/why-we-built-it.md) | Motivation, cost analysis, the breaking point |
| [Architecture Overview](docs/architecture-overview.md) | Components, data flow, protocol stack |
| [RTP Handling](docs/rtp-handling.md) | Audio format, bidirectional flow, jitter management |
| [Latency Analysis](docs/latency-analysis.md) | Where every millisecond goes |
| [Twilio Comparison](docs/twilio-comparison.md) | Cost and capability comparison at scale |

## When This Architecture Applies

This approach is designed for a specific scenario: **high-volume call centers (BPOs) running Asterisk-based dialers (VICIdial, GoAutoDial, etc.) that want to integrate AI voice agents with minimal infrastructure changes.**

If you are building a consumer-facing voice app with low call volume, Twilio is the right choice. If you are processing tens of thousands of minutes per month through a VICIdial dialer and every millisecond of latency and fraction of a cent per minute matters — this architecture eliminates an entire layer of unnecessary relay.

## About Klariqo

[Klariqo](https://klariqo.com) builds AI voice agents for BPOs, pay-per-call agencies, and call centers. Our AI handles outbound calls, qualifies leads, and warm-transfers to human closers. We offer direct VICIdial integration via SIP bridge — no Twilio dependency.

- **Website**: [klariqo.com](https://klariqo.com)
- **Contact**: hello@klariqo.com

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
