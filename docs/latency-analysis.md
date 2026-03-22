# Latency Analysis: Where Every Millisecond Goes

## The Latency Budget

Voice conversations have a hard perceptual threshold: delays above 500ms feel unnatural. The AI voice pipeline must fit within this budget, including both AI processing time and transport overhead.

The transport layer — how audio gets from the PBX to the AI worker and back — is the one component where architectural choices directly determine latency. STT, LLM, and TTS latencies are set by the models and providers you choose. Transport latency is set by how many intermediaries sit in the audio path.

## Full Latency Stack Comparison

| Component | Direct SIP Bridge | Via Twilio Relay | Difference |
|-----------|-------------------|------------------|------------|
| Network (PBX to first hop) | ~5ms | ~5ms | 0ms |
| SIP/Media relay processing | 0ms | ~40ms | **-40ms** |
| WebSocket transport to AI worker | ~10ms | ~50ms | **-40ms** |
| **STT processing** | ~150ms | ~150ms | 0ms |
| **LLM inference** | ~75ms | ~75ms | 0ms |
| **TTS generation (TTFB)** | ~40ms | ~40ms | 0ms |
| Return path (AI worker to PBX) | ~15ms | ~55ms | **-40ms** |
| **Total end-to-end** | **~295ms** | **~415ms** | **~-120ms** |

*Note: The ~120ms theoretical difference manifests as ~90ms in practice due to variable network conditions and Twilio's edge routing optimizations. The 90ms figure is based on production measurements.*

### Where Twilio Adds Latency

**Inbound path (caller audio → AI worker):**

1. **Twilio SIP processing (+15-20ms)**: Twilio receives the SIP INVITE, authenticates via IP ACL, routes to the correct account, and establishes the Media Streams session. This involves internal service-to-service calls within Twilio's infrastructure.

2. **Twilio media relay (+20-25ms)**: Audio from the SIP trunk is decoded, repackaged into the Media Streams WebSocket format, and transmitted to the AI worker. Twilio's Media Streams infrastructure includes buffering and potentially geographic routing between Twilio PoPs.

3. **Extended WebSocket hop (+25-30ms)**: The WebSocket connection from Twilio to the AI worker traverses the public internet from Twilio's nearest PoP. Depending on the geographic relationship between Twilio's PoP and the AI worker's location, this can vary significantly.

**Return path (AI audio → caller):**

The return path mirrors the inbound path. TTS audio sent from the AI worker travels back through the WebSocket to Twilio, where it is repackaged into RTP and sent back through the SIP trunk to Asterisk. The same intermediary hops add the same latency in reverse.

### Where Direct SIP Saves Latency

**Inbound path:**

1. **No relay processing (saves ~40ms)**: Audio goes directly from Asterisk to the bridge via RTP. The bridge base64-encodes the payload and sends it over WebSocket. No intermediary service processes or routes the audio.

2. **Shorter WebSocket hop (saves ~25-30ms)**: The bridge and AI worker can be co-located in the same datacenter or region. The WebSocket connection traverses a much shorter network path than Twilio PoP → AI worker.

**Return path:**

1. **Direct RTP return (saves ~40ms)**: TTS audio from the AI worker is decoded and sent directly as RTP to Asterisk. No intermediary repackaging or routing.

## Why 90ms Matters

### Cumulative Impact Per Call

A typical 3-minute qualifying call involves 15-20 conversational turns (caller says something, AI responds). Each turn involves one full round trip through the latency stack.

| Metric | Direct SIP | Via Twilio | Impact |
|--------|-----------|------------|--------|
| Latency per turn | ~295ms | ~415ms | -120ms per turn |
| 15 turns × latency | 4.4s total | 6.2s total | **1.8 seconds saved per call** |
| Perceived quality | Natural | Slightly laggy | Measurable difference |

1.8 seconds of cumulative delay across a 3-minute call translates to a conversation that feels 10% more sluggish. This is not a number — it is a feeling. The caller cannot articulate why the AI seems "slower" on the Twilio path, but their behavior reflects it: shorter patience, more interruptions, higher hang-up rates.

### The 500ms Threshold

Research on conversational latency (including studies by ITU-T G.114) establishes that one-way delays above 150ms begin to affect conversational flow, and round-trip delays above 300ms cause noticeable disruption.

In voice AI, the relevant metric is response latency: the time from when the caller stops speaking to when they hear the AI's response begin. This is the full stack — STT + LLM + TTS + transport.

| Configuration | Response Latency | Quality |
|---------------|-----------------|---------|
| Direct SIP (typical) | 280-350ms | Natural, responsive |
| Direct SIP (worst case) | 400-450ms | Acceptable |
| Twilio relay (typical) | 400-500ms | Borderline |
| Twilio relay (congestion) | 600-800ms | Noticeably laggy |

The direct SIP path keeps response latency consistently under 500ms, even under adverse conditions. The Twilio path operates near the threshold in normal conditions and exceeds it during Twilio congestion.

### Twilio Congestion Spikes

Twilio's Media Streams latency is not constant. During peak traffic hours or regional incidents, Media Streams latency can spike from its typical 40-50ms to 100-150ms. These spikes are unpredictable and outside your control.

When a Twilio spike adds 100ms to the typical 415ms response latency, total response time hits 515ms — above the threshold. The caller perceives a lag. If the spike persists for several turns, the caller may hang up.

With the direct SIP bridge, transport latency is determined by your own infrastructure. Network conditions between your bridge and AI worker are within your control (same datacenter, dedicated link, etc.). Spikes are rare and, when they occur, diagnosable.

## Real-World Production Measurements

Production calls through the direct SIP bridge show the following response latency distribution:

| Percentile | Response Latency |
|------------|-----------------|
| p50 (median) | ~310ms |
| p75 | ~350ms |
| p90 | ~400ms |
| p95 | ~440ms |
| p99 | ~480ms |

The p99 response latency of ~480ms means that 99% of conversational turns complete in under 500ms. Compare this to the Twilio path where p50 is already ~415ms and p99 can exceed 700ms.

## Optimizing Further

The ~295ms response latency on the direct SIP path breaks down as:

- **Transport**: ~30ms (15ms each way) — already near-optimal
- **STT**: ~150ms — depends on STT provider and model
- **LLM**: ~75ms — depends on model size and inference provider
- **TTS**: ~40ms (time to first byte) — depends on TTS provider

Further latency improvements require optimizing the AI processing components, not the transport. The SIP bridge has already reduced transport to near its theoretical minimum. The next gains come from:

1. **Faster STT**: Streaming STT with aggressive endpointing can reduce effective STT latency to ~100ms
2. **Speculative LLM inference**: Begin LLM inference before STT finalizes (using partial transcripts)
3. **Streaming TTS**: Send TTS audio as it is generated rather than waiting for full sentence synthesis (the bridge already supports this via incremental WebSocket media events)
4. **Self-hosted inference**: Co-locate STT + LLM + TTS on the same GPU server as the bridge, eliminating all network hops between processing stages

With aggressive optimization across the full stack, sub-200ms response latency is achievable — entering the range where AI responses feel instantaneous rather than merely "fast."
