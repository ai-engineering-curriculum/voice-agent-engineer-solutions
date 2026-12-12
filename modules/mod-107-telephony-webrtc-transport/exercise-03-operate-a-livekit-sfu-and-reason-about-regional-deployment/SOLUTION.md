# exercise-03 — Operate a LiveKit SFU and Reason About Regional Deployment — Reference Solution

## 1. Solution overview

This is a **design + operate** exercise. There is no single correct answer. The correct answer is **a defensible deployment plan** for a LiveKit-based voice-agent stack that names: which regions you run media in, how clients pick a region, how calls fail over, what your TURN posture is, and what the P50 / P95 mouth-to-ear latency budget looks like. Reviewers expect you to state the trade-offs explicitly, not pick the "fastest" option by vibe.

This solution covers:

- A minimal end-to-end bring-up of a LiveKit SFU (self-hosted, single-region) with an agent worker — enough to observe the control-plane / media-plane split in person.
- The regional-deployment decision matrix: self-hosted single-region → self-hosted multi-region → LiveKit Cloud, scored against latency, ops burden, compliance, and cost.
- A latency budget for the voice loop that makes clear where SFU placement fits (hint: it's one line item among many).
- A worked example for two contrasting traffic shapes.
- Rubric, common mistakes, references.

All LiveKit-specific configuration flags are cited to the current LiveKit documentation; the SFU surface moves fast enough that version-specific options carry `<!-- verify-at-runtime: ... -->` markers.

<!-- verify-at-runtime: re-check all LiveKit configuration keys, Cloud region names, and any pricing hint against https://docs.livekit.io before quoting externally. -->

## 2. Implementation

### 2.1 Single-region bring-up — the shape

A LiveKit room is a **three-process** picture:

```
  Browser / mobile WebRTC client  ─────────────┐
                                                │
                                                ▼
                                       ┌─────────────────────────┐
                                       │     livekit-server      │  <── SFU (media plane)
                                       │   (also issues JWTs)    │
                                       └────────────┬────────────┘
                                                    │
                                                    │  server-side SDK (room data,
                                                    │  track events, participant list)
                                                    ▼
                                       ┌─────────────────────────┐
                                       │   agent worker process  │  <── voice agent
                                       │  (STT → LLM → TTS      │       (your code)
                                       │   publishes audio track)│
                                       └─────────────────────────┘
```

Three concrete properties to internalize:

1. **The media plane is the SFU.** Audio/video RTP flows *client ↔ SFU ↔ other participants*. For a two-party voice agent, that's *client ↔ SFU ↔ agent-worker*. The SFU is the regional footprint.
2. **The control plane is the signaling WebSocket + JWT.** Token issuance is cheap and can be centralized; media is expensive and must be regional.
3. **The agent worker is a participant.** It joins the room with its own identity, subscribes to the caller's audio track, and publishes its TTS-rendered track. Its presence is what makes the architecture a "bot in a room" rather than a dedicated bot-only protocol.

### 2.2 Self-hosted single-region config (minimum viable)

`livekit.yaml` (truncated to the fields that matter for a voice agent):

```yaml
port: 7880
bind_addresses: [""]

rtc:
  tcp_port: 7881             # ICE/TCP fallback for UDP-blocked networks
  port_range_start: 50000    # UDP/RTP port range — open these in the firewall
  port_range_end:   60000
  use_external_ip: true      # publish NAT-resolved address to clients

turn:
  enabled: true
  tls_port: 5349             # RFC 8656 TURN-TLS; the one everyone can reach
  domain: turn.example.com
  cert_file: /etc/livekit/turn.crt
  key_file:  /etc/livekit/turn.key

keys:
  <API_KEY>: <API_SECRET>    # used to sign participant JWTs

room:
  max_participants: 10
  empty_timeout: 300         # seconds; destroy empty rooms

logging:
  level: info
  json: true
```

Key per-flag rationale:

| Flag | Why it matters for a voice agent |
|---|---|
| `rtc.tcp_port` | Enterprise networks blocking UDP egress will still reach you on 443/TCP. Without it, your coffee-shop and corporate connect rates diverge. |
| `rtc.port_range_*` | Each participant uses one UDP port on the server. Narrow range → cap on concurrency. 10 000 ports ≈ 10 000 participants. |
| `rtc.use_external_ip` | The SFU advertises its public IP in ICE candidates. Without it, the client receives `10.x.x.x` and the call never reaches media. |
| `turn.enabled: true` + TLS | TURN is your "always connects" fallback. Running TURN separately is also valid; co-locating it in LiveKit is the simple default. |
| `keys` | JWT HMAC secret. Rotate; do not ship in-git. |
| `room.empty_timeout` | Voice-agent rooms are short (minutes). An empty_timeout longer than ~5 min means you're paying for idle SFU memory. |

### 2.3 Server-side token issuance

A voice-agent backend never hands API secrets to the browser. It mints a short-lived JWT per call:

```python
# minting a participant token (Python livekit-server-sdk)
from livekit import api

token = (
    api.AccessToken(api_key, api_secret)
    .with_identity(f"caller-{user_id}")
    .with_name("Caller")
    .with_ttl(timedelta(minutes=10))
    .with_grants(api.VideoGrants(
        room_join=True,
        room=f"call-{call_id}",
        can_publish=True,
        can_subscribe=True,
    ))
    .to_jwt()
)
```

`api.LiveKitAPI(...).room.create_room(...)` lets you create rooms eagerly or lazily; for voice agents, eager creation lets the agent worker join first and be waiting.

### 2.4 Agent worker (shape, not full code)

The LiveKit Agents framework is the officially supported way to put a voice agent into a room. The minimum-viable shape:

```python
# agent_worker.py (sketch)
from livekit.agents import JobContext, WorkerOptions, cli
from livekit.agents.voice import VoiceAgent

async def entrypoint(ctx: JobContext):
    await ctx.connect()

    agent = VoiceAgent(
        stt=...,        # STT provider (exercise-03 of mod-103)
        llm=...,        # chat model
        tts=...,        # TTS provider
        vad=...,        # VAD (exercise-01 of mod-106)
    )
    await agent.start(room=ctx.room)

if __name__ == "__main__":
    cli.run_app(WorkerOptions(entrypoint_fnc=entrypoint))
```

For the exercise you do *not* need a production-grade agent — any LLM responding "hello, you said: <transcript>" is enough to exercise the SFU. The point is that you watch **two independent flows** on the SFU dashboard: inbound track from the caller, outbound track from the agent.

### 2.5 Regional-deployment decision matrix

This is the center of the exercise. Reviewers want to see this filled in, not glossed over.

Dimensions and suggested weights (re-weight per route):

| # | Dimension | Why it matters | Suggested weight |
|---|---|---|---|
| 1 | P95 RTT client ↔ SFU | Dominant line item in mouth-to-ear latency when the agent is remote. | 25 % |
| 2 | P95 RTT SFU ↔ agent worker | Second-biggest latency line when agent is centralized. | 15 % |
| 3 | Failover / regional diversity | What happens when a region is lost. | 15 % |
| 4 | Ops burden | On-call for TURN, SFU, autoscaling, capacity planning. | 10 % |
| 5 | Compliance / data residency | GDPR, HIPAA, FedRAMP — forces EU calls to stay in EU, US-fed calls on FedRAMP infra. | 10 % |
| 6 | Cost at expected QPS | Per-participant-minute + bandwidth. Cloud margin vs self-hosted break-even. | 10 % |
| 7 | TURN posture | Is TURN co-located? Is there a TURN-only path? | 5 % |
| 8 | Observability | Metrics, logs, call trace — visible from the dashboard or only via scraping? | 5 % |
| 9 | Vendor lock-in / exit cost | Can you migrate rooms, tokens, egress config? | 5 % |

Three deployment archetypes, scored:

| Dim (wt) | **Self-host single region** | **Self-host multi-region (geo-DNS + regional SFUs)** | **LiveKit Cloud (managed, global)** |
|---|---|---|---|
| 1. Client↔SFU P95 (25 %) | − Users far from the region see 150–300 ms RTT | ++ Nearest-region routing keeps RTT ≈ 20–60 ms for most users | ++ Managed global mesh does the same, you don't run it |
| 2. SFU↔agent P95 (15 %) | ++ If agent is co-located with SFU | + Only if you also distribute the agent worker | + Cloud lets the agent connect to the user's region via SIP/dispatch rules |
| 3. Failover (15 %) | − Region loss = outage | + Clients can re-connect to a sibling region | ++ Managed failover; status-page-backed SLA |
| 4. Ops (10 %) | ~ Moderate (one SFU to monitor) | − Multi-region bumps on-call surface 3–5× | ++ You don't run it |
| 5. Compliance (10 %) | ++ Full control (you can run in a HIPAA VPC or an EU-only cluster) | ++ Same | ~ Depends on the Cloud region you pin and the compliance addons available |
| 6. Cost (10 %) | ++ Cheapest at steady-state high utilization | + Still cheaper if you're big enough to amortize ops | − Highest sticker price but no ops line item |
| 7. TURN (5 %) | + You own it; you also own it breaking | + Same | ++ Managed; often geo-routed |
| 8. Observability (5 %) | ~ Build your own dashboards (Prom scraping of LiveKit metrics endpoint) | ~ Same but across regions | ++ Dashboard out of the box |
| 9. Lock-in (5 %) | ++ Just an open-source binary | ++ Same | ~ Dispatch/egress features are Cloud-only |

Scoring note: `++` meets or exceeds the bar for a voice agent, `+` meets it, `~` partial, `−` below.

### 2.6 Worked decisions for two routes

**Route A — US-domestic consumer voice agent, bursty peaks of 500 concurrent calls, no residency constraint.**

*Winner:* LiveKit Cloud, pinned to the US region.

Reasoning:

- Dimension 1 (25 %): Cloud gets you near-optimal client↔SFU RTT without you running a multi-region stack.
- Dimension 4 (10 %): At 500 concurrent peak, your on-call budget is limited; running your own geo-distributed SFU adds a pager rotation.
- Dimension 6 (10 %): At this scale Cloud is more expensive per minute but cheaper total-cost-of-ownership once you price a 24/7 SRE.
- *Flip condition:* Scale to steady-state 10 k+ concurrent and self-hosted multi-region amortizes — revisit the break-even.

**Route B — EU healthcare voice agent, 50 concurrent calls peak, GDPR + strict data-residency.**

*Winner:* Self-hosted single-region in a Frankfurt or Paris VPC, HIPAA-/ISO-27001-aligned.

Reasoning:

- Dimension 5 (10 %, weighted up to ~25 % for this route): Compliance makes the LiveKit Cloud default non-starter unless they explicitly offer the right residency guarantees. Even then, legal would rather you own the key material.
- Dimension 1 (25 %): All users are in-region, so a single EU SFU already wins on RTT.
- *Flip condition:* Expansion to a second country in-region; add a second SFU and geo-DNS.

### 2.7 Latency budget — where the SFU sits

A total mouth-to-ear budget for a voice agent is typically **< 800 ms P95** for "feels responsive," **< 1500 ms P95** for "acceptable." The SFU is one line item among about ten:

```
Client capture + encode   (Opus 20 ms frames)              20–40 ms
Client→SFU RTT (one leg)                                   20–150 ms
SFU jitter buffer                                          40–120 ms
SFU→agent RTT (one leg)                                    5–150 ms
Agent VAD + end-of-utterance                               80–300 ms  (mod-106)
STT finalization                                           100–400 ms (mod-103)
LLM time-to-first-token                                    200–800 ms (external)
TTS time-to-first-audio                                    100–400 ms (mod-104)
Agent→SFU RTT (one leg)                                    5–150 ms
SFU→client + decode + playout                              40–120 ms
──────────────────────────────────────────────────────────────────────
Typical P50                                                ~700–900 ms
Typical P95                                                ~1.2–1.8 s
```

The SFU and transport contribute roughly **100–400 ms** in aggregate (two client legs + two agent legs + jitter buffer). Moving the SFU regionally close to the user eats one leg of ~100 ms (in the long-haul case); moving the agent worker co-located with the SFU eats another ~100 ms. Beyond that, you're optimizing the *other* components of the budget, not the SFU.

The failure mode is to spend engineering weeks shaving 20 ms off SFU hops while the LLM TTFT is still 800 ms. Rank-order by line item size before optimizing.

### 2.8 TURN-only testing

Every region plan is a lie until you've tested the TURN-only path. The script:

```bash
# force every ICE candidate to relay
chrome --webrtc-ice-candidate-filter=relay  # equivalent to pc.iceTransportPolicy='relay'
```

If the call still establishes and the stats show inbound-rtp from the TURN relay IP, you have a real fallback. If it fails, your TURN credentials, STUN/TURN ports, or firewall rules are wrong — usually one of:

- TURN TLS port (5349) not open on the LB.
- TURN REST credential generator (RFC 7635) returning expired creds.
- `use_external_ip: false`, so TURN advertises `10.x.x.x`.

## 3. Validation steps

1. **Bring up the SFU locally.** `docker run --rm -p 7880:7880 ... livekit/livekit-server`. Confirm `/` returns `Live.`. Visit the LiveKit Meet sample app (or `agents-playground`) with a dev token; join a room; speak.
2. **Join two participants to the same room.** Verify RTP flows by watching `livekit-server` logs or by running `getStats()` in the browser. The participant-count metric at `/metrics` should read 2.
3. **Agent worker joins.** Launch `python agent_worker.py dev` (LiveKit Agents dev mode). Confirm a third participant shows up in the room, that it subscribes to the caller's audio track, and that it publishes its own.
4. **Observe mouth-to-ear latency.** Use the loopback audio-level trick: play a brief pop on the client, log the agent's audio-level RTP-header-extension spike timestamps on both ends. Record the P50/P95 delta.
5. **Kill the SFU.** `docker kill livekit-server`. Client should see `ConnectionState: disconnected`. Restart. If you have reconnect logic, the client should rejoin without a page reload.
6. **Simulate a TURN-only network.** Set `iceTransportPolicy: 'relay'` in the browser. Call should still work. If it does not, fix your TURN config before moving on.
7. **Pull the SFU `/metrics`.** Confirm counters: `livekit_room_participants`, `livekit_rtc_packets_lost`, `livekit_rtc_bytes_sent`. Export to Prometheus.
8. **Regional smoke test.** Spin up a second SFU in another region. From a client near region B, prefer region B (via geo-DNS or your own routing). Measure the P95 RTT reduction. If it isn't ≥ 30 ms for a trans-continental hop, your region switch didn't actually happen.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Local bring-up | 10 % | Candidate can get `livekit-server` + an agent worker running and screenshots prove a three-participant call | Uses production-shaped `livekit.yaml` (TURN TLS, port range, external IP) |
| Token issuance | 10 % | Server-side JWT with short TTL and least-privilege grants | Grants are per-route (no `room_admin` for callers) |
| Regional matrix | 25 % | At least 7 dimensions filled in, each weighted and justified | Flip-condition sentences for the two closest runners-up, each tied to a measurable |
| Two-route worked example | 15 % | One compliance-constrained, one unconstrained, with different winners | Decision references an explicit SLA or legal control |
| Latency budget | 15 % | Candidate sketches the full voice loop, names the SFU contribution as a share of the total | Measured numbers (not estimates) from the candidate's own test calls |
| TURN posture | 10 % | TURN co-located or dedicated; TURN-only path tested | REST-credential path (RFC 7635) with time-limited creds |
| Observability | 10 % | `/metrics` scraped; alert on `participants_lost > 0` and `rtc_packets_lost_ratio > 5%` | Call-trace correlation ID flows SFU → agent → log aggregator |
| Failover drill | 5 % | Candidate killed the SFU, verified client recovery | Documented RTO; shows the alert that fired |

Below 70 % is a fail-and-redo. The most common sub-70 failure is a plan that picks LiveKit Cloud without naming the compliance constraints that would preclude it (or the inverse — a self-host plan that didn't quantify the ops cost).

## 5. Common mistakes

- **Treating LiveKit Cloud and self-host as "the same thing with a different bill."** They aren't. Cloud bundles dispatch (SIP, egress, telephony), observability, and failover; self-host means you write all of that yourself. Your regional-deployment matrix must weight ops burden.
- **Running multi-region for a 50-call-peak workload.** Multi-region is only useful when your traffic is actually multi-regional. 50 concurrent calls, all in one country, is a single-region problem.
- **Forgetting the agent worker in the latency budget.** If the SFU is in Oregon and the agent worker is in Virginia, every call pays the cross-country RTT twice. Co-locate the worker with the SFU, or run a worker per region.
- **Publishing `use_external_ip: false`.** Causes "silent call" bugs because the client cannot reach the SFU at the advertised candidate. Always test from outside your cluster's network.
- **Not opening the UDP port range.** LiveKit's RTC port range needs to be open end-to-end to the SFU. Behind a managed LB, that usually means a Network Load Balancer, not an Application LB.
- **Compliance by assertion.** A matrix cell saying "HIPAA ✓" is not evidence. Name the control family (encryption-at-rest, data residency, BAA signed by vendor) and the artifact.
- **TURN posture as an afterthought.** Enterprise networks will blackhole your UDP. Without a working TURN-TLS/443 fallback, your "self-hosted" plan has a double-digit connect-rate deficit.
- **No TURN credential rotation.** Static TURN credentials in the client are a credential leak; use REST credentials (RFC 7635) with 1-hour expiry.
- **Over-weighting latency vs reliability.** 50 ms faster that drops 2 % of calls is a worse voice agent than 50 ms slower that drops 0.1 %. The matrix should include a reliability dimension even if it's just "SLA %".
- **No autoscaling plan.** Single-SFU plans that don't name a capacity model (participants per vCPU, bandwidth per NIC) break the first time marketing runs a promo.

## 6. References

Primary — LiveKit documentation:

- LiveKit docs home — `https://docs.livekit.io/`
- LiveKit server configuration — `https://docs.livekit.io/home/self-hosting/deployment/`
- LiveKit Agents framework — `https://docs.livekit.io/agents/`
- LiveKit SIP / telephony integration — `https://docs.livekit.io/sip/`
- LiveKit Cloud regions and architecture — `https://docs.livekit.io/home/cloud/`
- LiveKit load balancing / distributed deployment — `https://docs.livekit.io/home/self-hosting/distributed/`

Primary — standards:

- RFC 8445 — ICE — `https://datatracker.ietf.org/doc/html/rfc8445`
- RFC 8656 — TURN — `https://datatracker.ietf.org/doc/html/rfc8656`
- RFC 7635 — Session Traversal Utilities for NAT (STUN) REST Token credentials for TURN — `https://datatracker.ietf.org/doc/html/rfc7635`
- RFC 7874 — WebRTC Audio Codec and Processing Requirements — `https://datatracker.ietf.org/doc/html/rfc7874`
- W3C `webrtc` — `https://www.w3.org/TR/webrtc/`

Standards / policy anchors referenced indirectly:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework` — used in the compliance dimension of the matrix for data-residency and audit-log controls.
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Source policy note. LiveKit's configuration keys, dashboard shape, and Cloud pricing move frequently; all version-sensitive claims carry `<!-- verify-at-runtime: ... -->`. The multi-region failover characterization is a structural claim (not a vendor-performance claim) and is sourced from the docs references above.
