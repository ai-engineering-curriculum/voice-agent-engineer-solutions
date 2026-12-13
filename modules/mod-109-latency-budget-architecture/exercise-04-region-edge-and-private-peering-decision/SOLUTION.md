# exercise-04 — Region, Edge, and Private Peering Decision — Reference Solution

## 1. Solution overview

A voice agent stacks four networks on top of each other: the caller → edge PoP, edge PoP → SFU, SFU → application region, application region → each model vendor. Mouth-to-mouth latency is the sum of RTTs (and buffer delays) across all four, repeated on the return path. The budget in exercise-01 only balances if each of these network hops is **short** and **in the same latency neighborhood**. This exercise is the design document that produces the regional deployment plan.

The decision has three axes:

1. **Region strategy.** Single-region (one cloud region, every component), multi-region active/active, or regionalized (call enters the region it was born in and never leaves). Each has different cost and operational properties.
2. **Edge placement.** Where the media endpoint lives relative to the caller. For WebRTC: SFU PoPs. For PSTN: SIP gateways. For managed platforms: whatever the vendor offers.
3. **Private peering.** When to replace public internet transit between your application region and a vendor (STT/LLM/TTS) with a dedicated interconnect — AWS Direct Connect / Azure ExpressRoute / GCP Interconnect, or vendor-provided private link.

The deliverable is a **decision document** that:

- Establishes the per-hop latency inventory for a candidate deployment.
- Compares two or three candidate architectures against the exercise-01 budget.
- Picks one with explicit rationale.
- Lists the failure modes and the on-call runbook entries.
- Includes a cost model (because regional deployments are where cost goes to die).

<!-- verify-at-runtime: Cross-region RTTs, AWS/GCP/Azure region catalogs, and vendor region availability all change. Numbers below are **planning** numbers from public cloud-ping datasets; re-measure against your own corporate accounts before committing. -->

## 2. Implementation

### 2.1 The hop inventory

Call the components C (caller), E (edge PoP / SFU), A (application region where orchestrator runs), S (STT vendor), L (LLM vendor), T (TTS vendor), D (data store — Postgres, vector DB, session store).

A single turn walks: `C → E → A → S → A → L → A → T → A → E → C`. Every arrow is RTT/2 for the first byte plus bytes-in-flight for subsequent bytes. Any arrow that crosses an ocean adds ~70–130 ms to the median turn and much more to the tail.

Baseline rule: **keep A, S, L, T within one region, and E within one geographical region of C.**

### 2.2 Candidate architectures

Three candidates, each priced for a single-product US-national rollout with ~100 concurrent calls and an 800 ms mouth-to-mouth budget.

#### Candidate A — "Single-region, central edge"

```
C (US) → E = us-east-1 → A = us-east-1 → {S, L, T} = us-east-1
```

- **Latency.** Great when C is on the East Coast (RTT 20–40 ms); poor when C is in Seattle/LA (RTT 60–90 ms). US coast-to-coast adds ~70 ms RTT, i.e. ~35 ms each way per leg — doubles media network leg from exercise-01.
- **Cost.** Lowest. One VPC, one set of vendor contracts, one on-call rotation.
- **Resilience.** Weakest. A us-east-1 regional incident takes the whole product down.

#### Candidate B — "Multi-region, follow-the-caller"

```
C (US-E) → E=us-east-1  → A=us-east-1 → {S,L,T}=us-east-1
C (US-W) → E=us-west-2  → A=us-west-2 → {S,L,T}=us-west-2
```

- **Latency.** Each caller gets a sub-40 ms edge RTT on average. Best mouth-to-mouth across the user population.
- **Cost.** 2× everything if the data plane runs 24/7 in both. Session store (D) is the hard part: cross-region reads add 70 ms, which blows the glue leg. Options: (a) regional data stores with a shared ID allocator, (b) a single-writer multi-reader pattern (Aurora Global, Spanner), (c) a KV cache in region and eventual sync.
- **Resilience.** Good. us-east-1 failure costs you half the users but not all. With a global DNS / Anycast front-door, you can even reroute the East Coast to us-west-2 during an outage — at the cost of adding ~70 ms cross-country RTT, pushing some callers to ~1 s mouth-to-mouth.
- **Vendor region availability.** All big STT/LLM/TTS vendors offer us-east/us-west. International (EU, APAC) has gaps — some only ship us-east or us-east+eu-west. Verify before committing to a region.

#### Candidate C — "SFU edge, centralized compute"

```
C (any) → E (nearest PoP, dozens globally) → A = us-east-1 → {S, L, T} = us-east-1
```

- **Latency.** Media edge is close to the caller (great for jitter / packet loss), but A→E crosses the continent/ocean, which inflates the server-side legs by whatever (E, A) RTT is. For a London caller on a London edge with A in us-east-1, add ~80 ms RTT ≈ ~40 ms per leg.
- **Cost.** Mid. One central application region; SFU PoPs are cheap (LiveKit Cloud, Twilio, Cloudflare Calls either managed, or self-hosted on small instances).
- **Use case.** Best when the caller is international but the vendor footprint is us-only. Also default pattern for managed platforms (LiveKit Cloud, Retell, Vapi) that terminate media at an edge and tunnel to your orchestrator over one long-lived gRPC connection.
- **Trap.** The hop "E → A → vendor" is three hops stitched together; each is a separate public-internet path and each has its own tail. Private peering between E and A (next section) collapses two of those hops into one deterministic link.

### 2.3 Hop-by-hop RTTs — planning numbers

| Hop pair | Typical p50 RTT (ms) | Notes |
|---|---:|---|
| US-E caller ↔ us-east-1 | 20–40 | Good |
| US-W caller ↔ us-east-1 | 60–90 | Transcontinental |
| US ↔ eu-west-1 | 80–110 | Transatlantic |
| US ↔ ap-northeast-1 | 130–170 | Transpacific |
| us-east-1 ↔ us-west-2 (AWS backbone) | 60–70 | AWS private backbone, lower jitter than public internet |
| us-east-1 ↔ eu-west-1 (AWS backbone) | 70–80 | Same |
| Application region ↔ vendor (same region) | 2–10 | Dominated by vendor-internal routing |
| Application region ↔ vendor (cross region, public internet) | +cross-region RTT | Adds full RTT to every per-vendor hop |
| Application region ↔ vendor (private link) | 1–5 | Deterministic; cuts jitter by 5–10× |

Source: public cloud-ping datasets (AWS/GCP both publish round-trip measurements); re-measure from your own accounts because peering arrangements change.

### 2.4 Private peering — when it pays for itself

Options:

- **Cloud → cloud private backbone** (same cloud). us-east-1 → us-west-2 on AWS crosses AWS's own backbone; no public internet. Latency is good *and* tail is tight. Default for intra-cloud multi-region.
- **Cloud → vendor private link.** OpenAI's Azure deployment accepts Private Link in Azure. Anthropic / AWS Bedrock is in-region by design. Deepgram offers private cloud deployments. ElevenLabs, Cartesia, and others vary. Private link removes a public-internet hop and eliminates its tail; typical benefit is 5–20 ms on the median and 50–200 ms on p99.
- **Dedicated interconnect.** AWS Direct Connect, Azure ExpressRoute, GCP Partner Interconnect — between your on-prem call-center infrastructure and a cloud region. Mandatory for regulated-industry PSTN gateways; optional otherwise.

Decision heuristic: **buy private peering if the pair (A, vendor) appears on the critical path of every turn and you observe p99 > 2 × p50 on that hop.** The fixed cost is in the hundreds to low thousands of dollars a month; if it moves p99 by 100 ms and your product's conversion depends on being under 1 s, the trade is obvious.

### 2.5 The recommended architecture

For the stated problem (US-national, 100 concurrent, 800 ms p50):

**Candidate C with private peering** between the SFU PoPs and us-east-1, and a hot-standby in us-west-2 that owns the SFU PoPs on the West Coast.

- Edge: LiveKit Cloud (or self-hosted LiveKit on four small instances in {us-east-1, us-west-2, eu-west-1, ap-northeast-1}).
- Application region: us-east-1 primary, us-west-2 warm standby (behind a Route53 health-checked record).
- Vendors: all in us-east-1 if available; those with us-west-2 add a second contract in that region to support failover without re-routing.
- Data store: Aurora Global Database or equivalent; writes in us-east-1, reads also in us-west-2.

This gets the US population under 800 ms p50 on the happy path, keeps p99 bounded by the private-link SLA, and survives a us-east-1 outage with a 2–5 minute failover that costs the median user ~70 ms until the SFU PoP catches up.

### 2.6 Cost — the shape, not the number

- **Compute.** Two regions × orchestrator fleet. ~1.5× single-region (warm standby, not full active/active).
- **Network.** Cross-region transfer is $0.02/GB on AWS; a voice turn is ~50 KB of audio and ~5 KB of text. At 100 concurrent × 10 turns/min × 10 hours/day = ~600k turns/day = ~33 GB/day = ~$20/day cross-region. Trivial.
- **Private link.** $0.03/hour per endpoint + data. ~$25/month per endpoint. Low. Worth it to shave p99.
- **SFU.** Managed (LiveKit Cloud, Twilio, Cloudflare) is $0.001–$0.005 per participant-minute; self-hosted at 100 concurrent is one or two small VMs per PoP.
- **Vendor APIs.** This is the biggest line item and is orthogonal to regional choice. Multi-region matters only in that you need vendor contracts in both regions, which most vendors do not surcharge.

### 2.7 Failure modes and runbook stubs

- **Vendor region outage.** Fail over calls to the standby region; mouth-to-mouth gets worse by ~70 ms for US callers for the duration. Runbook: flip orchestrator's `VOICE_DEFAULT_REGION` env var, confirm new turns hit the standby STT/LLM/TTS, drain old calls (they finish on their original region).
- **SFU PoP outage.** Clients reconnect to the next-nearest PoP. Jitter spike for the 1–2 seconds it takes to re-ICE. Alert fires only if the reconnect fails.
- **Cross-region data store lag.** If the global DB falls behind the primary by > 1 s, session lookups on the standby read stale state. Policy: freeze writes on the primary before promoting standby; accept a 1–5 s "we are reconfiguring" message.
- **Private link saturation.** Private link is a fixed-bandwidth pipe. Saturation puts everything on it into congestion. Alert on `aws.directconnect.virtual_interface_bps_in > 70% capacity`.
- **DNS / Anycast route flap.** The primary cause of mystery p99 spikes. Keep a dashboard of per-user-RTT by resolved edge PoP; if it jumps across users simultaneously, DNS/Anycast moved.

### 2.8 Decision log

Record the **rejected** options and **why**. Future reviewers rebuild context fastest from the losers, not the winner.

| Option | Rejected because |
|---|---|
| Single-region us-east-1 | West Coast median mouth-to-mouth exceeds 900 ms; p99 regularly > 1.5 s per shadow-traffic trial |
| Multi-region active/active | 2× compute cost unjustified at 100 concurrent; data plane complexity (cross-region writes) adds > 100 ms on the glue leg for half the users |
| Managed platform (Retell / Vapi) | Fast to ship but commits the budget to their TTFT numbers; revisit after the first production year |
| Public internet from A to vendor | p99 on OpenAI us-east-1 observed > 2 × p50 in 2024-2025 window; private link estimated 50–200 ms improvement; cost < $100/month |

## 3. Validation steps

1. **Produce the hop inventory** for your candidate. Every arrow has a measured RTT (from `tcpping`, `iperf`, or the cloud-ping public dataset) with a date stamp.
2. **Run shadow traffic.** Route a sampled 1% of calls through the candidate stack and log the full exercise-02 span tree. Compare p50 and p95 mouth-to-mouth against the exercise-01 budget.
3. **Measure variance by caller location.** Group callers by resolved edge PoP; compare per-PoP p50. A PoP whose p50 is > 2× the median is misconfigured or oversubscribed.
4. **Test the regional failover.** Fail the primary application region deliberately in a staging call; measure how long until the standby accepts new calls and what the mouth-to-mouth is during the transition.
5. **Simulate vendor region outage.** Blackhole traffic to the primary LLM vendor; the orchestrator should retry on the standby region within 1 RTT and measurable mouth-to-mouth degradation must stay under the 1.2 s soft fail.
6. **Cost reconciliation.** Pull the first month's bill and reconcile line items against the cost model in §2.6. Any line > 2× the plan is either a modeling error or an operational bug.
7. **Record the decision.** The doc produced is the artifact. Put it under version control with the budget doc from exercise-01; cross-link them.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Hop inventory | 15 % | Every arrow in the candidate has a measured RTT + date | Variance (p50 vs p99) called out per arrow |
| Candidate comparison | 15 % | ≥ 2 candidates compared against the exercise-01 budget | Includes a managed-platform candidate for comparison |
| Recommendation + rationale | 20 % | One candidate chosen; rationale ties to specific numbers | Rejected options have explicit reasons in a decision log |
| Private peering decision | 10 % | Explicit buy / don't-buy with triggering metric | Cost-per-shaved-ms calculated |
| Failure modes | 10 % | ≥ 4 failure modes named with detection signal + runbook stub | Includes DNS/Anycast flap and private-link saturation |
| Cost model | 10 % | Numbers for compute / network / vendor / peering | Reconciled against first-month bill |
| Budget alignment | 10 % | Chosen architecture's p50 ≤ exercise-01 target | Also meets the p95 target |
| Internationalization note | 10 % | If applicable, EU / APAC strategy documented | Vendor-region availability matrix |

Below 70 % is a rewrite. Most common failure: picking candidate B (active/active) without pricing it out, discovering six months later that cross-region data costs 10× the plan.

## 5. Common mistakes

- **"Multi-region" with a single-region database.** The database RTT is now the budget. Session reads cross-region are 70+ ms every turn.
- **Ignoring vendor region availability.** You commit to eu-central-1 and then discover your TTS vendor only has us-east-1 and eu-west-1 regions. Every turn now crosses eu-central ↔ eu-west, ~15 ms both ways.
- **Picking an SFU PoP solely on RTT to the caller.** The PoP → application region hop matters just as much. A Tokyo PoP talking to a us-east-1 orchestrator is worse than a us-east-1 PoP for a Tokyo caller *if* most of the latency is on the server-side legs, which it usually is.
- **Managed platform lock-in.** Retell / Vapi / Bland are great to ship with but you inherit their TTFT numbers. Measure them with exercise-02 and compare to self-managed before committing to a yearlong contract.
- **Treating private peering as "free latency."** Private link reduces p99 jitter; it does not reduce p50 by much (that's dominated by distance). Its payoff is tail, not median.
- **No decision log.** Six months later the architecture seems arbitrary; someone proposes "going multi-region" and the team re-litigates the original decision because the reasons aren't written down.
- **No cost reconciliation.** The architecture is right but the finance team discovers you've spent 3× the budget on cross-region data transfer because nobody priced it.
- **Failing over without a smoke test.** The first production failover is the one that *also* reveals the IAM role doesn't exist in the standby region. Exercise the failover on a quarterly cadence in game days.
- **Benchmarking only the happy path.** p99 is set by the public-internet weather. Measure during peak hours and across a day-week cycle.
- **Choosing a region to be "close to the vendor."** Vendors advertise region names, not interconnect topology; "us-east-1" at two vendors can still be 10 ms apart. Measure.

## 6. References

Primary standards and public documentation:

- ITU-T Recommendation G.114 — One-way transmission time — `https://www.itu.int/rec/T-REC-G.114`
- RFC 3550 — RTP — `https://datatracker.ietf.org/doc/html/rfc3550`
- RFC 8656 — TURN — `https://datatracker.ietf.org/doc/html/rfc8656`
- RFC 8445 — ICE — `https://datatracker.ietf.org/doc/html/rfc8445`
- W3C WebRTC — `https://www.w3.org/TR/webrtc/`

Cloud documentation (regions, interconnect):

- AWS Regions and Availability Zones — `https://aws.amazon.com/about-aws/global-infrastructure/regions_az/`
- AWS Direct Connect — `https://aws.amazon.com/directconnect/`
- AWS PrivateLink — `https://aws.amazon.com/privatelink/`
- Google Cloud Regions — `https://cloud.google.com/about/locations`
- Google Cloud Interconnect — `https://cloud.google.com/network-connectivity/docs/interconnect`
- Azure regions — `https://azure.microsoft.com/en-us/explore/global-infrastructure/geographies/`
- Azure ExpressRoute — `https://learn.microsoft.com/en-us/azure/expressroute/`
- AWS Latency Dashboard (community) — measure, don't quote from memory
- GCP latency published measurements — `https://cloud.google.com/compute/docs/regions-zones/global-regions`

Governance / risk anchors (regional strategy intersects data residency and compliance):

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Related exercises:

- exercise-01 — Mouth-to-mouth budget — the targets this architecture must hit
- exercise-02 — OpenTelemetry spans — the measurements that validate it
- exercise-03 — Streaming graph — unaffected by region, same win applies
- exercise-05 — Latency budget CI gate — catches regressions when a region drifts

Practitioner implementation examples:

- LiveKit regional deployment docs — `https://docs.livekit.io/`
- Twilio Media Streams regional endpoints — `https://www.twilio.com/docs/voice/media-streams`
- Cloudflare Calls — `https://developers.cloudflare.com/calls/`

Source policy note. Specific RTT numbers in §2.3 are planning numbers drawn from publicly observed cloud-ping datasets. Re-measure against your own corporate network accounts quarterly; peering arrangements and backbone capacity change silently. All numbers in this doc carry the spirit of `<!-- verify-at-runtime -->`.
