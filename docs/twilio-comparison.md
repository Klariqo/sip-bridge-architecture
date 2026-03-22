# Twilio vs. Direct SIP: Cost and Capability Comparison

## Monthly Cost at Scale

Twilio charges three separate per-minute fees to relay audio between a SIP endpoint and a WebSocket-based voice AI worker:

| Twilio Component | Per-Minute Cost | Purpose |
|-----------------|-----------------|---------|
| SIP Inbound | $0.004 | Terminates the SIP call from the PBX |
| Media Streams | $0.004 | Bridges audio to a WebSocket |
| Recording | $0.0025 | Records the call |
| **Total relay** | **$0.0105** | |

With the direct SIP bridge, all three charges are eliminated. The bridge handles SIP termination, WebSocket bridging, and recording itself.

### Monthly Savings by Volume

| Monthly Minutes | Twilio Relay Cost | Direct SIP Relay Cost | Monthly Savings | Annual Savings |
|----------------|-------------------|-----------------------|-----------------|----------------|
| 1,000 | $10.50 | $0.00 | $10.50 | $126 |
| 5,000 | $52.50 | $0.00 | $52.50 | $630 |
| 10,000 | $105.00 | $0.00 | $105.00 | $1,260 |
| 25,000 | $262.50 | $0.00 | $262.50 | $3,150 |
| 50,000 | $525.00 | $0.00 | $525.00 | $6,300 |
| 100,000 | $1,050.00 | $0.00 | $1,050.00 | $12,600 |
| 500,000 | $5,250.00 | $0.00 | $5,250.00 | $63,000 |

### Infrastructure Cost of the Bridge

The direct SIP bridge runs on a GCP e2-standard-2 VM (2 vCPU, 8GB RAM) at approximately $50/month. This single VM handles 50+ concurrent calls.

At 100,000 minutes/month:
- **Twilio relay**: $1,050/month
- **Bridge VM**: ~$50/month
- **Net savings**: ~$1,000/month

The bridge pays for itself at just 5,000 minutes/month ($52.50 Twilio savings vs. ~$50 VM cost). Every minute above that is pure savings.

## What Costs Remain

The SIP bridge eliminates relay/transport costs. It does not eliminate AI processing costs. These remain identical regardless of transport method:

| AI Component | Approximate Cost/Min | Same on Both? |
|-------------|---------------------|---------------|
| Speech-to-text (STT) | $0.005-0.010 | Yes |
| Language model (LLM) | $0.001-0.005 | Yes |
| Text-to-speech (TTS) | $0.010-0.075 | Yes |
| **AI processing total** | **$0.016-0.090** | **Yes** |

The total cost per minute of a voice AI call is: AI processing + transport. The bridge zeroes out the transport term.

## Feature Comparison

| Capability | Twilio Media Streams | Direct SIP Bridge |
|-----------|---------------------|-------------------|
| **Audio relay** | Managed, global PoPs | Self-hosted, single region |
| **Latency** | ~90ms added round-trip | ~15ms round-trip |
| **Recording** | Built-in, API accessible | Self-implemented, cloud storage |
| **Call control** | Full Twilio API (hold, transfer, conference) | SIP BYE, custom transfer signals |
| **DTMF** | Built-in detection and forwarding | In-band or RFC 2833 passthrough |
| **Compliance** | SOC 2, HIPAA BAA, PCI DSS | Your responsibility |
| **Scaling** | Automatic, Twilio-managed | Manual, VM-based |
| **Monitoring** | Twilio Console, dashboards | Custom logging and metrics |
| **Failover** | Built-in geographic redundancy | Manual multi-instance setup |
| **Setup complexity** | API key + webhook URL | SIP bridge deployment + configuration |
| **PBX integration** | SIP trunk (complex) | SIP extension (simple) |

## When Twilio Is the Right Choice

Twilio makes sense when:

- **Low volume**: Below 5,000 minutes/month, the relay cost ($52.50/month) is less than running your own infrastructure.
- **No DevOps team**: Twilio is fully managed. The SIP bridge requires server management, monitoring, and incident response.
- **Regulatory requirements**: Twilio provides SOC 2, HIPAA BAA, and PCI DSS compliance out of the box. With the bridge, you are responsible for your own compliance posture.
- **Global distribution**: Twilio has points of presence worldwide. If your callers and AI workers are in different continents, Twilio's edge network reduces long-haul latency.
- **Rapid prototyping**: Getting a voice AI demo running with Twilio takes an hour. The SIP bridge requires more upfront engineering.
- **Non-SIP sources**: If your calls come from PSTN numbers (not a PBX), you still need a telco carrier like Twilio to terminate those calls.

## When Direct SIP Wins

The direct SIP bridge is superior when:

- **High volume BPOs**: Above 10,000 minutes/month, the cost savings are significant and growing. At 100,000 minutes/month, you save over $12,000/year.
- **Latency-sensitive applications**: AI voice agents that qualify leads and transfer to human closers need to sound natural. The 90ms latency improvement keeps response times consistently under 500ms.
- **VICIdial/Asterisk environments**: The bridge registers as a SIP extension — the same way a human agent's phone registers. No SIP trunk configuration, no dial plan changes, no codec negotiation. Onboarding a new client takes 10 minutes.
- **Operational independence**: Your voice AI availability is not dependent on Twilio's uptime. You control the entire audio path.
- **Cost optimization at scale**: When you are selling voice AI as a service at per-minute rates, every fraction of a cent in COGS matters. Eliminating $0.0105/min of relay cost can be the difference between a viable margin and an unsustainable one.

## Hybrid Architecture

The two approaches are not mutually exclusive. A practical production architecture uses both:

- **Direct SIP bridge** for high-volume BPO clients running VICIdial/Asterisk. These clients have a PBX, they process thousands of calls daily, and they benefit from the latency and cost improvements.
- **Twilio** for PSTN inbound (callers dialing a phone number), low-volume clients, and geographic regions where you do not have bridge infrastructure.

The key architectural insight that enables this hybrid model: the AI processing worker does not know which transport is being used. The bridge emits Twilio-compatible WebSocket events. The worker processes calls identically regardless of whether they arrive via Twilio or via the bridge. There is no code fork, no configuration flag, no special handling. The transport layer is fully abstracted.

This means you can migrate clients from Twilio to direct SIP incrementally, one at a time, with zero changes to your AI stack. If a problem arises, routing the client back through Twilio is a configuration change, not a code rollback.

## Total Cost of Ownership

For a BPO processing 50,000 minutes/month:

| Cost Component | Twilio Transport | Direct SIP Bridge |
|---------------|-----------------|-------------------|
| Twilio relay ($0.0105/min) | $525/month | $0/month |
| Bridge VM (e2-standard-2) | — | ~$50/month |
| AI processing (STT+LLM+TTS) | ~$1,500/month | ~$1,500/month |
| DevOps time (bridge maintenance) | — | ~2 hrs/month |
| **Total monthly** | **~$2,025** | **~$1,550** |
| **Annual** | **~$24,300** | **~$18,600** |
| **Annual savings** | — | **~$5,700** |

At 100,000 minutes/month, the annual savings exceed $12,000. At 500,000 minutes/month, over $63,000/year. The savings scale linearly with volume while the bridge infrastructure cost remains nearly flat.
