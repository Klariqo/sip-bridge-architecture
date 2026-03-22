# Why We Built a Twilio-Free SIP Bridge

## The Cost Problem

Twilio charges three separate fees to relay audio between a SIP endpoint and a WebSocket-based AI worker:

| Component | Per-Minute Cost | What It Does |
|-----------|----------------|--------------|
| SIP Inbound | $0.004 | Receives the SIP call from the PBX |
| Media Streams | $0.004 | Streams audio to/from a WebSocket |
| Recording | $0.0025 | Records the call audio |
| **Total** | **$0.0105** | **Pure relay overhead** |

These costs are purely for transport — moving audio from point A to point B. The AI processing stack (speech-to-text, language model, text-to-speech) has its own costs on top of this.

At scale, the relay cost becomes significant:

| Monthly Minutes | Twilio Relay Cost | Annual Relay Cost |
|----------------|-------------------|-------------------|
| 1,000 | $10.50 | $126 |
| 10,000 | $105.00 | $1,260 |
| 50,000 | $525.00 | $6,300 |
| 100,000 | $1,050.00 | $12,600 |
| 500,000 | $5,250.00 | $63,000 |

A mid-sized BPO processing 100,000 minutes per month pays $12,600 per year just to have Twilio relay audio. For a company running AI agents at scale, this is $12,600 of pure overhead that adds no value — it only adds latency.

## The Latency Problem

Twilio adds approximately 90ms of round-trip latency to voice AI interactions. Here is where that time goes:

**With Twilio:**
1. Audio leaves Asterisk via SIP trunk → travels to Twilio's nearest PoP (~5ms)
2. Twilio processes the SIP session, transcodes if needed, and routes to Media Streams (~40ms)
3. Twilio forwards audio over WebSocket to the AI worker (~50ms including Twilio's internal routing)

**Without Twilio:**
1. Audio leaves Asterisk via SIP extension → travels to the bridge on the same network or nearby datacenter (~5ms)
2. Bridge encodes and forwards over WebSocket to the AI worker (~10ms)

The difference: ~90ms per direction. In a voice conversation, this adds up.

### Why 90ms Matters

Conversational AI has a strict latency budget. Humans perceive delays above 500ms as unnatural — the AI sounds like it is "thinking" rather than conversing. The typical voice AI pipeline consumes:

- **STT (speech-to-text)**: ~150ms to recognize what the caller said
- **LLM (language model)**: ~75ms to generate a response
- **TTS (text-to-speech)**: ~40ms to begin generating audio

That is ~265ms of irreducible AI processing time. Add 10-15ms for network transport on the direct path, and total response latency sits around 280-295ms — comfortably under the 500ms threshold.

With Twilio in the path, the same pipeline totals ~415ms. That is still under 500ms in ideal conditions, but Twilio's latency is not constant. During congestion or regional routing changes, Media Streams latency can spike to 100ms+, pushing total response time to 600-800ms. At that point, the conversation feels sluggish. Callers lose patience. Transfer rates drop.

In production, our direct SIP bridge delivers consistent sub-500ms response latency. The Twilio path occasionally spikes above 800ms during Twilio congestion periods.

## The Reliability Problem

When you route calls through Twilio, your voice AI availability is bounded by Twilio's availability. Twilio experiences outages — their status page documents multiple incidents per quarter affecting Media Streams, SIP trunking, or specific regions.

With a direct SIP bridge:
- Your AI availability depends only on your own infrastructure
- A bridge server crash affects only calls on that server, not all clients globally
- You can run multiple bridge instances behind a load balancer for redundancy
- Failover happens in seconds, not whenever Twilio resolves their incident

For BPOs where downtime means lost revenue — agents sitting idle, leads going unanswered — this operational independence is worth more than the cost savings.

## The Breaking Point: VICIdial SIP Trunk Setup

The theoretical case for eliminating Twilio was clear from day one. What actually forced us to build the bridge was the practical nightmare of configuring SIP trunks between VICIdial and Twilio.

VICIdial runs on Asterisk. Twilio accepts SIP traffic via Elastic SIP Trunking. In theory, connecting them is straightforward. In practice, we spent days debugging:

- **Dial plan conflicts**: VICIdial's dial plan expects specific SIP URI formats. Twilio expects different formats. Getting them to agree required custom dial plan rules that broke other VICIdial functionality.
- **Codec mismatches**: VICIdial's Asterisk was configured for G.711 mulaw. Twilio's trunk negotiated G.711 alaw or Opus depending on the region. Codec transcoding added latency and quality loss.
- **IP ACL whitelisting**: Twilio requires whitelisting the VICIdial server's IP. VICIdial servers behind dynamic IPs or NAT required workarounds. Clients with multiple VICIdial servers needed multiple ACL entries.
- **Registration vs. trunk authentication**: Some VICIdial installations use registration-based auth, others use IP-based auth. Twilio supports both but with different configuration flows.
- **One-way audio**: The most common failure mode. SIP negotiation succeeded, calls connected, but audio flowed in only one direction. NAT traversal, symmetric RTP settings, and STUN configuration varied per VICIdial installation.

We spent four days debugging SIP trunk configuration with one client. Their VICIdial administrator, an experienced telephony engineer, joined a one-hour call to troubleshoot. The trunk still did not work reliably.

The SIP bridge eliminated all of this complexity. Instead of configuring a SIP trunk (a bilateral peering relationship between two PBX systems), we register as a SIP extension (a unilateral client connection to the PBX). This is the same mechanism a desk phone uses. Every VICIdial administrator knows how to create a SIP extension — it is the first thing they do when adding a new agent.

Client onboarding went from "days of SIP debugging" to "10 minutes":

1. Client creates a SIP phone extension in VICIdial admin
2. Client shares: extension number, password, VICIdial server IP
3. We update bridge configuration and restart

No dial plans. No trunks. No codec negotiation. No IP whitelisting on the client side. The bridge handles everything.

## The Result

| Metric | Before (Twilio Relay) | After (Direct SIP Bridge) |
|--------|----------------------|--------------------------|
| Relay cost per minute | $0.0105 | $0.00 |
| Response latency | 600-800ms | Sub-500ms |
| Client onboarding time | Hours to days | ~10 minutes |
| Twilio dependency | Full | None |
| PBX configuration required | SIP trunk + dial plan | SIP extension only |
| Concurrent calls per VM | N/A (Twilio-managed) | 50+ on e2-standard-2 |

The bridge is live in production, processing thousands of calls for BPO clients. It runs as a systemd service on a GCP e2-standard-2 instance with automatic restart on crash. Total infrastructure cost for the bridge itself is the VM cost — approximately $50/month for a machine that handles 50+ concurrent calls.
