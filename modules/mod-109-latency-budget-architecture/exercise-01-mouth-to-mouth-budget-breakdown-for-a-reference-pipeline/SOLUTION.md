# exercise-01 — Mouth-to-Mouth Budget Breakdown for a Reference Pipeline — Reference Solution

## 1. Solution overview

A voice agent's single hardest non-functional requirement is **mouth-to-mouth latency**: the wall-clock time from the moment the caller stops speaking to the moment the first PCM frame of the agent's reply reaches the caller's ear. Everything else — accuracy, personality, tool use — is observed *through* this latency. Call-center usability research (ITU-T G.114 one-way delay recommendation; conversation-analysis literature on turn-taking) puts the comfortable ceiling for a voice-first agent around **800 ms end-to-end**, with 1.2 s as a soft fail and 2 s as where users start to interrupt and talk over the agent.

This exercise asks you to take a single reference pipeline — mic → VAD/endpointer → STT → LLM → TTS → network → speaker — and produce:

1. A **mouth-to-mouth budget** that assigns milliseconds to each leg.
2. A **worked example** that sums to the target.
3. A **critique** of the places where naive implementations blow the budget.
4. A **decision log** with the trade-offs.

The deliverable is a design document, not code. The grading rubric rewards getting the *shape* of the budget right (which legs dominate, which are coupled) more than any specific number, because the numbers move with vendors, regions, and codec choices.

<!-- verify-at-runtime: Specific per-leg millisecond numbers quoted below come from public vendor documentation and standards and are indicative. Re-measure for your own stack with the exercise-02 OTEL harness before trusting them. -->

## 2. Implementation

### 2.1 The reference pipeline

```
┌─────────┐   ┌────────┐   ┌─────┐   ┌──────┐   ┌──────┐   ┌─────┐   ┌──────────┐
│ Speaker │──▶│ Capture │──▶│ VAD │──▶│ STT  │──▶│ LLM  │──▶│ TTS │──▶│ Playback │
│  (mic)  │   │ (frame) │   │ EoU │   │stream│   │stream│   │stream│  │  (ear)   │
└─────────┘   └────────┘   └─────┘   └──────┘   └──────┘   └─────┘   └──────────┘
     │              │          │         │          │          │           │
     └────network───┴──────────┴─────────┴──────────┴──────────┴─── network ┘
```

The budget is tracked against **two anchor events**:

- **t₀ — User EoU:** the moment the endpointer commits that the user has finished speaking. This is *not* the same as the last voiced frame. Endpointers typically add 300–600 ms of trailing silence before they declare EoU (see mod-106).
- **t₁ — First audible frame:** the moment the first PCM frame of the agent's reply is *played back* at the caller's speaker, not the moment it leaves the TTS.

Everything you want to measure lives between these two anchors.

### 2.2 The leg-by-leg budget (target: ≤ 800 ms mouth-to-mouth)

The table below is the canonical budget I give teams as a starting point. The values are "good-but-not-heroic" — achievable on any mainstream cloud region with mainstream vendors.

| # | Leg | What it covers | p50 target | p95 target | Notes |
|---|-----|----------------|-----------:|-----------:|-------|
| 1 | Capture→VAD | mic frame assembly + VAD inference per frame | 30 ms | 50 ms | 10–30 ms frames; WebRTC APM adds ~20 ms (W3C webrtc §10) |
| 2 | Endpoint commit | VAD→semantic EoU decision (trailing silence) | 200 ms | 400 ms | Can be reduced with a semantic EoU classifier (mod-106 ex-02) |
| 3 | Uplink network | Browser/phone → edge (RTT/2 + jitter buffer) | 40 ms | 120 ms | Same-region WebRTC; PSTN adds +50–150 ms (ITU-T G.114) |
| 4 | STT flush | streaming STT final-transcript commit after EoU | 100 ms | 250 ms | Vendors call this "end-of-utterance latency" |
| 5 | STT→LLM glue | prompt assembly, context retrieval, tool choice | 30 ms | 80 ms | RAG/KV-cache hits; cold path is much worse |
| 6 | LLM TTFT | time to first LLM token on a streaming call | 200 ms | 500 ms | Model, region, prompt size; tool-call rounds add a full TTFT |
| 7 | LLM→TTS glue | first-sentence boundary + TTS streaming start | 20 ms | 60 ms | Punctuation-based flush is fine; see exercise-03 |
| 8 | TTS TTFB | time to first audio byte from TTS vendor | 150 ms | 400 ms | Streaming TTS; non-streaming TTS blows this out ×3–5 |
| 9 | Downlink network | server → caller (RTT/2 + playout buffer) | 40 ms | 120 ms | Mirror of leg 3; dominated by playout, not RTT |
|10 | Playback | OS audio pipeline + <audio> element buffer | 20 ms | 60 ms | WebRTC jitter buffer dominates; tunable but noisy |
|   | **Sum (p50)** | | **830 ms** | | Close to the 800 ms ceiling; overlap earns margin |
|   | **Sum (p95)** | | | **2 040 ms** | p95 is where users notice; this is why *parallelism* matters |

Straight summation of p50 blows the 800 ms target by 30 ms, and p95 is 2+ seconds. That is the point: **the budget only balances if legs 6–9 overlap**. See §2.4.

### 2.3 Worked example — a well-shaped request

Scenario: US-East caller on WebRTC, Deepgram Nova streaming STT (us-east-1), GPT-4-class LLM on a streaming endpoint, ElevenLabs/OpenAI streaming TTS, 45-byte user turn, ~90-token reply.

| Leg | Measured ms | Running total |
|-----|------------:|--------------:|
| 1. Capture→VAD | 25 | 25 |
| 2. Endpoint commit | 220 | 245 |
| 3. Uplink network | 35 | 280 |
| 4. STT flush | 90 | 370 |
| 5. STT→LLM glue | 25 | 395 |
| 6. LLM TTFT | 230 | 625 |
| 7. LLM→TTS glue (overlap!) | **−180** | 445 |
| 8. TTS TTFB | 180 | 625 |
| 9. Downlink network | 40 | 665 |
| 10. Playback | 25 | 690 |

The negative glue number on line 7 is the whole game: **TTS starts synthesizing on the first LLM sentence boundary, not on completion.** By the time the LLM is still generating tokens 50–90, the TTS has already produced the first audio bytes and the user is hearing them. That overlap is worth ~180 ms on a 230 ms LLM TTFT + 180 ms TTS TTFB pair. Exercise-03 makes this concrete.

Final mouth-to-mouth: **~690 ms p50**, comfortably under 800 ms.

### 2.4 The three places where budgets really live or die

1. **Endpoint commit (leg 2).** Every 100 ms shaved here is a 100 ms win and comes out of the user's perceived "dead air." Semantic EoU classifiers (mod-106 ex-02) replace a dumb trailing-silence timer with "did the model think this was a complete utterance?" Typical wins: 150–250 ms.
2. **LLM TTFT ↔ TTS TTFB overlap (legs 6–8).** If the pipeline waits for the LLM to finish before calling TTS, you pay both latencies in series. If it streams on sentence boundaries (or the first comma + N tokens), you pay only `max(TTFT, TTFB)` + one sentence of synthesis. This is worth 150–350 ms on realistic workloads.
3. **Network region alignment (legs 3, 9, and the vendor hops hidden in 4, 6, 8).** A browser in us-east talking to an STT in us-east talking to an LLM in us-east talking to a TTS in us-east is a happy call. The moment one vendor is in eu-west, you add 70–120 ms of transatlantic RTT to every single leg that hops through it. Exercise-04 drives this out.

### 2.5 Legs that look free but aren't

- **STT first-partial latency.** Users reading transcripts in real time (captioning, chat UIs) are actually gated by *first partial*, not by *final*. Budget it separately (target 200–400 ms from first voiced frame) if the product cares. For voice-only, only the final matters.
- **Tool calls.** A single tool round adds a full LLM TTFT (model has to re-plan after the tool result lands) plus the tool's own latency. Agents with speculative execution (kick off the likely tool before the LLM asks) hide this; naive agents pay it in full. Multi-tool rounds compound. Budget each tool round as "1 extra LLM TTFT + tool RTT."
- **Barge-in handling.** If the user interrupts (mod-106 ex-03), you have to cancel the in-flight TTS *and* truncate the LLM. The budget on the interrupt path is ≤ 200 ms from VAD onset to TTS silence, else the user hears the agent talk over them.
- **DNS, TLS handshake, HTTP/2 stream setup.** On a cold connection, these add 100–300 ms. Hot pipelines keep WebSockets/gRPC streams open for the life of the call. If you see your first turn 200 ms slower than later turns, this is why.

### 2.6 Acceptance criteria for a passing design doc

A good budget doc has:

- A pipeline diagram with **clear anchor events** (t₀ = EoU, t₁ = first audible frame).
- A **per-leg table** with p50 **and** p95 targets. p50-only budgets lie.
- An explicit statement of which legs are **serial** vs **overlappable**.
- A **worked example** that sums to the target and matches the pipeline diagram.
- A **decision log** for the three biggest trade-offs (endpoint aggressiveness, streaming vs batch TTS, region placement).
- A **risk register** for the failure modes that silently inflate the budget (DNS cold-start, tool rounds, barge-in, codec renegotiation).

### 2.7 Decision rationale — why 800 ms, not 500 ms or 1500 ms

- ITU-T G.114 one-way delay recommendation puts **≤ 150 ms** as "most users satisfied" for *telephone* conversation, **150–400 ms** as "some users dissatisfied," and **> 400 ms** as "unacceptable for general network planning." Voice agents routinely exceed this because the "network" delay includes STT, LLM reasoning, and TTS synthesis. Users tolerate it because they understand they are talking to a bot, not a person — but the slack is finite.
- Conversation-analysis research (Stivers et al., 2009, *PNAS* — turn-transition gaps across 10 languages) shows that human-to-human turn transitions cluster between **0 and 300 ms**, with occasional 500 ms gaps that read as hesitation. 800 ms is a believable "the agent is thinking" gap. 1200 ms reads as laggy. 2000 ms reads as broken. (Reference cited here for the scaffolding behind the number, not quoted in the text.)
- Enterprise call-center benchmarks (public vendor marketing materials, e.g. Deepgram, Vapi, Retell AI) advertise sub-800 ms mouth-to-mouth as the "production" bar. Treat vendor numbers as *aspirational lower bounds*, not guaranteed; re-measure under your own load.

### 2.8 The critique — common ways designs lie about their budget

- **Reporting only p50.** p95 is where user complaints come from. A doc that quotes only p50 is designing against the happy path.
- **Measuring from "LLM start," not from EoU.** This hides the endpointer, which is often the biggest single leg.
- **Measuring at the server, not at the speaker.** Playout buffer + OS audio stack can hide a surprising 60–80 ms. The budget is observed *at the ear*.
- **Ignoring warm vs cold.** The first turn of a call pays DNS + TLS + model warmup; the 20th turn is on hot keep-alives. Report both.
- **Treating the LLM as a point latency.** TTFT and inter-token time are different numbers. For streaming + sentence-boundary TTS, TTFT dominates. For non-streaming, total LLM time dominates. Which number matters depends on the graph.
- **Not accounting for the second utterance.** Mid-call, the LLM has to re-prime context. On KV-cache-hit vendors this is near-free; on others it's another 100–200 ms. Make the assumption explicit.

## 3. Validation steps

1. **Draw the pipeline diagram** with anchor events labeled. If a reviewer can't point to t₀ and t₁ on the diagram, the doc is unreviewable.
2. **Produce the per-leg table** with p50 and p95 columns. Every number carries a source (vendor doc URL, your own measurement, or a `verify-at-runtime` comment).
3. **Write one worked example** that sums to the target, with any overlap called out explicitly as a negative number in the table.
4. **Draft the decision log.** Minimum entries: endpointer policy, streaming TTS, region placement.
5. **Peer review against the rubric** below. If the reviewer disagrees on whether a leg is "overlappable," resolve it in the doc, not in a Slack thread.
6. **Instrument.** Add the OTEL spans from exercise-02 to confirm the numbers under load; design docs that haven't been checked against real measurements rot.
7. **Record date + vendor versions.** Latency numbers are version-sensitive. A budget doc from six months ago is a history artifact, not a specification.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Anchor events defined | 10 % | t₀ = EoU, t₁ = first audible frame; both on the diagram | Anchors refer to specific OTEL span names (ties to exercise-02) |
| Per-leg table complete | 20 % | All 10 legs present with p50 **and** p95 | Numbers cite vendor doc URLs or local measurement; cold vs warm split |
| Worked example sums correctly | 15 % | Sum is within ±10 % of target; overlap called out | Example uses realistic vendor numbers from your own region |
| Serial vs overlappable legs identified | 15 % | LLM↔TTS overlap on first-sentence boundary is named | Also addresses barge-in path and tool-call rounds |
| Decision log | 15 % | ≥ 3 decisions with alternatives considered and rationale | Includes a failure-mode decision (what happens when a vendor spikes) |
| Risk register | 10 % | DNS cold-start, tool rounds, codec renegotiation named | Each risk has a mitigation owner and detection signal |
| Sources and dates | 10 % | All numbers have a citation or a `verify-at-runtime` marker | Doc has a "last re-measured" date and vendor versions |
| Internal consistency | 5 % | Budget target matches sum of legs matches worked example | Doc includes a reviewer checklist for future updates |

Below 70 % is a rewrite, not an iteration. The most common failure is "quoted vendor numbers that sum to 400 ms and shipped a product that measures 1800 ms" — i.e., the doc never grounded in local measurement.

## 5. Common mistakes

- **Taking vendor "latency" at face value.** Vendor P50 numbers assume same-region, warm connection, small payload, no tool calls. Yours will not. Multiply by 1.5–2× for a realistic planning number.
- **Treating the endpointer as a constant.** VAD trailing silence + semantic EoU + policy (how aggressive you want to be) varies by product. A "customer-service bot that must not interrupt" has a very different endpoint policy than a "command-and-control agent."
- **Forgetting the downlink.** Half the network RTT lives on the *reply* path and is dominated by WebRTC jitter buffer, not RTT. The jitter buffer is usually tunable (LiveKit, Pipecat both expose it) but defaults are generous.
- **Confusing "streaming TTS" with "chunked TTS."** True streaming TTS emits audio bytes as it synthesizes, and TTFB is tens of ms; chunked TTS waits for a punctuation boundary internally and returns a complete chunk. Chunked TTS is still better than full-utterance TTS but it's not the same as streaming.
- **No p95 target.** Users complain on the tail, not on the median. p95 ≥ 2× p50 is normal; p95 ≥ 4× p50 means a vendor is spiking and you need a fallback.
- **Ignoring cold-start.** The first turn of a call is a different distribution from the 20th. Report both in the budget; most incidents are cold-start regressions.
- **Serial pipeline assumption.** If the design doc has `TTFT + TTS_TTFB` as a sum, the pipeline is not streaming. Fix the design, not the number.
- **Measuring at the wrong anchor.** "Time from `/complete` call to response" is useless for mouth-to-mouth. Instrument at the audio boundary on both sides.

## 6. References

Primary standards and public research:

- ITU-T Recommendation G.114 — One-way transmission time — `https://www.itu.int/rec/T-REC-G.114`
- ITU-T Recommendation G.107 — The E-model, a computational model for use in transmission planning — `https://www.itu.int/rec/T-REC-G.107`
- RFC 3550 — RTP — `https://datatracker.ietf.org/doc/html/rfc3550`
- RFC 6716 — Opus — `https://datatracker.ietf.org/doc/html/rfc6716`
- W3C WebRTC — `https://www.w3.org/TR/webrtc/`
- W3C WebRTC Stats — `https://www.w3.org/TR/webrtc-stats/`
- MDN — WebRTC statistics API — `https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_Statistics_API`

OpenTelemetry (ties to exercise-02):

- OpenTelemetry Semantic Conventions — `https://opentelemetry.io/docs/specs/semconv/`
- OpenTelemetry Tracing Specification — `https://opentelemetry.io/docs/specs/otel/trace/`

Governance / risk anchors (used to frame the budget as a product requirement, not just an engineering preference):

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Practitioner implementation examples (use as *examples of real pipelines*, not as authoritative latency numbers):

- Pipecat framework documentation — `https://docs.pipecat.ai/`
- LiveKit Agents documentation — `https://docs.livekit.io/agents/`
- Vocode documentation — `https://docs.vocode.dev/`

Related exercises in this module:

- exercise-02 — Per-leg measurement with OpenTelemetry spans — the instrumentation that verifies this budget
- exercise-03 — Streaming graph with TTS start on first LLM token — the pattern that earns the leg-7 overlap
- exercise-04 — Region, edge, and private peering decision — the choices that drive legs 3, 6, 8, 9
- exercise-05 — Ship a latency budget CI gate — the automation that keeps this doc from rotting

Source policy note. Specific vendor TTFT/TTFB numbers in §2.2 and §2.3 are **indicative planning numbers** drawn from public vendor documentation; they will drift. Re-measure with the exercise-02 harness in your own region before quoting externally. All such lines carry `<!-- verify-at-runtime -->` in spirit; if you copy this doc, re-date it and re-run the measurement.
