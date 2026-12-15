# exercise-03 — Build the Conversational Eval Harness — Turn-Taking, Barge-In, TTFA, Mouth-to-Mouth, Interrupt Recovery — Reference Solution

## 1. Solution overview

ASR and TTS eval measure components. A voice *agent* fails at the seams — the places the components talk to each other. The seams are where turn-taking, barge-in, endpointing, TTFA, mouth-to-mouth latency, and interrupt recovery live. This exercise builds a conversational eval harness that measures the seams directly.

Five targeted metrics, each with a known-good definition, each with a replayable test scenario:

1. **Endpointer latency / correctness** — when did the user stop, and did we notice?
2. **Barge-in detection latency + false-barge-in rate** — when the user interrupts, how fast do we stop talking, and how often do we stop when they didn't actually interrupt?
3. **Time-To-First-Audio (TTFA)** — from end-of-user-speech to the first audio frame the user hears.
4. **Mouth-to-mouth (m2m) latency** — the same measurement done well: from the user's last speech frame to the first playback frame of the reply, including transport.
5. **Interrupt recovery** — after a barge-in, does the agent (a) actually stop, (b) acknowledge the interrupt, and (c) resume coherently on the next turn?

The harness drives the agent with scripted dialogue traces (recorded or synthetic), captures timestamped events at every boundary (ties to the mod-110 ex-01 event contract and the mod-109 ex-02 OTel spans), and reports distributions per metric with CI gates.

<!-- verify-at-runtime: W3C WebRTC and getStats() API are maintained specs with periodic updates. Re-check the W3C links cited in §6 before pinning new attribute names. -->

## 2. Implementation

### 2.1 Metric definitions — the part everyone gets wrong

Every one of these metrics has at least two plausible-looking definitions. Pick one per metric, document it in the harness, and never silently change it.

| Metric | Definition (canonical) | Common wrong definition |
|---|---|---|
| **Endpoint latency** | `t(VAD.endpoint event) − t(last speech sample above threshold)` | `t(endpoint) − t(VAD.silence event)` — ignores detector latency |
| **TTFA** | `t(first TTS audio frame rendered to speaker) − t(VAD.endpoint)` | `t(first LLM token) − t(STT.final)` — hides TTS synthesis latency |
| **Mouth-to-mouth** | `t(first playback frame of reply reaching user ear) − t(user's last speech frame in air)` | Same as TTFA, but ignores transport (WebRTC egress + playout buffer) |
| **Barge-in detection latency** | `t(VAD.speech during assistant-speaking) − t(barge-in audio onset)` | `t(TTS cancel command) − t(VAD.speech)` — measures cancellation, not detection |
| **Barge-in stop latency** | `t(last audible playback frame after cancel) − t(VAD.speech)` | `t(cancel command issued)` — a clip can keep playing from the local buffer |
| **False barge-in rate** | events where VAD fired `speech` during assistant and no intended user speech occurred | Hard to define without ground truth — see §2.4 |
| **Interrupt recovery** | binary per interrupt: `acknowledged within one turn AND resumed coherent` | "Did it stop talking" — stopping is the easy part |

Anchor points `t(VAD.endpoint)` and `t(first playback frame)` map to mod-109 ex-01's `t₀` / `t₁` and to OTel span boundaries built in exercise-06. The eval harness consumes those traces; it does not reinvent them.

### 2.2 Test corpora

Three corpora, each targeting a different failure class.

```
conversational-eval/
  corpora/
    scripted/                  # synthesized or human-recorded, with known boundaries
      endpointing/             # trailing-pause variations: 0.2 s, 0.4 s, 0.8 s, 1.6 s
      bargein/                 # overlapped speech with ground-truth onset
      false-barge/             # user coughs/sighs/ums during agent speech
      long-turn/               # 20-30 s user turns; disfluencies
      multilingual/            # per-language endpointing & barge-in
    replay/                    # captured production sessions + anonymized traces
    adversarial/               # deliberate attacks (TTS loopback feedback, overlapped VAD attacks)
```

Rules for building each:

- **Scripted corpus is source-of-truth for boundaries.** You know exactly when speech started and ended because you controlled the recording. Ground-truth labels come from the recording itself (markers in the WAV editor, a companion JSON).
- **Replay corpus is for representativeness.** No ground-truth boundaries, so only use it for distributional checks (median TTFA, barge-in event rates). Never gate on it alone.
- **Adversarial corpus is small but catches specific bugs.** TTS-loopback (the agent "hears" itself), impulse noises (door slams misclassified as speech), sibilance that the VAD confuses with the agent still talking.

Pin corpora with checksums. Replay corpus grows via PR; scripted corpus is append-only.

### 2.3 Capture plane

The harness needs timestamped events at six boundaries per turn. Source them from OTel spans (exercise-06) rather than inventing a parallel plane:

| Event | Source | Units |
|---|---|---|
| `t_user_speech_onset` | VAD edge event | audio-clock ms |
| `t_user_speech_offset` | last-speech-sample threshold | audio-clock ms |
| `t_endpoint` | VAD endpointer | monotonic ns (span end) |
| `t_stt_final` | STT span end | monotonic ns |
| `t_llm_first_token` | LLM `first_token` event | monotonic ns |
| `t_tts_first_audio` | TTS `first_audio` event | monotonic ns |
| `t_playback_first` | client-side playback hook | monotonic ns |

All events share one trace per turn (mod-109 ex-02). The harness reads the trace and computes derived metrics; it does not run the agent itself.

### 2.4 False-barge-in rate — the hard metric

"The agent paused when the user didn't actually interrupt." You need ground truth for "didn't actually interrupt," which the replay corpus does not have. Options:

1. **Scripted corpus with deliberate non-speech sounds.** Cough tracks, keyboard clacks, laughter, "mm-hmm" backchannels (which arguably are not interrupts). The harness knows which are intended interrupts and which are not.
2. **Human-labeled sample of replay sessions.** 200–500 false-barge candidates listened to by a second human; tag each as `interrupt` / `backchannel` / `non-speech`. Expensive but authoritative; grow slowly.
3. **Session outcome correlation.** In production, infer false barge-in from downstream user behavior: the user did not re-ask, did not re-ground, did not complain, continued the previous intent. Heuristic only.

Report `false_barge_rate` per corpus with the method it was measured by. Never pool across methods.

### 2.5 Interrupt recovery scoring

For each barge-in in the scripted corpus:

1. **Stop check.** Playback must stop within `barge_in.stop_target` (e.g., 300 ms p95). Binary pass/fail.
2. **Acknowledge check.** The reply to the interrupting turn either (a) explicitly references the interrupt (`sorry, go ahead`), (b) silently answers the new question without repeating the previous answer, or (c) explicitly continues the previous task because the interrupt was a backchannel. Scored by an LLM judge (exercise-04) using the agent's own policy as the rubric.
3. **Coherence check.** The next turn does not re-emit content from the cancelled turn. Measured by n-gram overlap between the cancelled TTS text and the next TTS text; > 60 % overlap is a fail (the agent "restarted its sentence" instead of adapting).

Each is reported separately and as a combined pass rate. Combined pass is a sensitive number — any production agent will fail at least one of the three on some fraction of interrupts.

### 2.6 Running the harness

```python
# runner.py
def run(engine, corpus):
    turns = load_turns(corpus)
    rows = []
    for t in turns:
        trace = engine.play(t.audio_track, record_trace=True)  # OTel trace back
        m = derive_metrics(trace, t.ground_truth)
        rows.append(m)
    return summarize(rows)
```

`derive_metrics` is a pure function over the trace + ground truth. Keep it pure so you can replay captured traces for free.

Report shape:

```json
{
  "harness_sha": "<git>",
  "engine":      {"name": "...", "revision": "..."},
  "corpora":     {"scripted": "<sha>", "replay": "<sha>", "adversarial": "<sha>"},
  "metrics": {
    "endpoint_latency_ms":        {"p50": 220, "p95": 410, "p99": 820, "n": 1800},
    "ttfa_ms":                    {"p50": 480, "p95": 920, "p99": 1600},
    "mouth_to_mouth_ms":          {"p50": 730, "p95": 1280, "p99": 2100},
    "barge_in_detect_ms":         {"p50": 150, "p95": 320, "p99": 580},
    "barge_in_stop_ms":           {"p50": 240, "p95": 420, "p99": 710},
    "false_barge_rate":           {"scripted": 0.021, "labeled_replay": 0.034, "method": "..."},
    "interrupt_recovery": {
      "stop_pass":      0.96,
      "ack_pass":       0.87,
      "coherence_pass": 0.91,
      "combined_pass":  0.82,
      "n_interrupts":   500
    }
  }
}
```

### 2.7 CI merge gate

Budgets echo the mod-109 ex-01 targets, raised above sensitivity floors:

| Metric | Fail-gate (vs pinned baseline) |
|---|---|
| Endpoint latency p95 | > +80 ms |
| TTFA p95 | > +120 ms |
| Mouth-to-mouth p95 | > +150 ms |
| Barge-in detect p95 | > +50 ms |
| Barge-in stop p95 | > +100 ms |
| False-barge rate (scripted) | > +1.0 point absolute |
| Interrupt recovery combined pass | < −3 points absolute |
| Any single corpus stratum (e.g., "long-turn") p95 | > +150 ms |

Alert on improvements too: a sudden drop can mean a span emission bug (missing the slow tail) rather than a real win.

### 2.8 Decision rationale — three choices worth defending

1. **Timestamps come from the trace, not the eval.** The alternative is a sidecar clock the harness maintains. That drifts and double-counts. The OTel trace built in exercise-06 is the source of truth; the eval is a pure projection.
2. **Three corpora, three roles.** Scripted ground truth, replay distribution, adversarial corner cases. One corpus hides at least one class of regression.
3. **Interrupt recovery scored by three separate checks.** A single "did it recover" boolean is easy to game. The three-part score decomposes the failure modes (stop vs acknowledge vs coherence).

### 2.9 Governance and safety ties

- **NIST AI RMF — Measure 2.5 (Validity), 2.7 (Monitoring), 2.8 (Usability).** Interrupt handling is squarely a usability metric; false-barge rate is the ethics-adjacent metric (agent cutting off the user feels disrespectful and violates accessibility expectations).
- **OWASP ML Top 10 — ML01 (Input Manipulation Attack).** Adversarial audio (TTS-loopback feedback, impulse spoof) sits in the adversarial corpus; the harness is where you detect failure.
- **MITRE ATLAS — AML.T0051 (Prompt Injection via multimodal).** An attacker can speak over the agent to inject instructions; interrupt-recovery testing is a defense that exposes whether the agent then "hears" and acts on the injected content.
- **Accessibility.** Longer endpointing is needed for some users (older adults, non-native speakers, users who stutter). The harness supports per-stratum targets, so a product that configures 800 ms endpoints for an accessibility mode can still be gated on its own baseline.

## 3. Validation steps

1. **Ground-truth round-trip.** For 20 scripted clips with known onset/offset markers, derive VAD timestamps and confirm the harness's `endpoint_latency_ms` equals the independently-measured truth within 10 ms.
2. **Replay independence.** Run the harness twice on the same captured traces. Metrics are bit-identical (metrics are pure functions of trace + ground truth).
3. **Sanity against mod-109 ex-01 targets.** Harness p95 numbers are within budget on the current prod engine. If they are not, either the engine broke or the budget was aspirational — distinguish.
4. **False-barge calibration.** Introduce 50 deliberate cough/clack events in `false-barge/`. The current engine's rate matches its known performance (e.g., ~2 %); a deliberately-tuned-down VAD moves the rate up.
5. **Interrupt recovery subscore agreement.** For 100 barge-ins, compute stop/ack/coherence separately and have a human verify 20 by listening. Agreement ≥ 80 % on the hardest subscore (ack).
6. **Adversarial corpus live-fire.** Play TTS loopback into the input; confirm the agent does not falsely detect user speech (if it does, you have a critical false-barge regression).
7. **Per-language parity (multilingual corpus).** Each supported language's endpoint p95 is within 20 % of English. Large gaps mean a VAD or endpointer biased to English rhythms.
8. **CI gate dry run.** Introduce a 300 ms sleep in TTS synthesis; TTFA p95 fails; CI blocks the PR with an actionable diff.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Metric definitions documented | 15 % | Each metric has a canonical definition and names the "wrong" version | Definitions tied to exercise-06 span boundaries |
| Corpora | 15 % | Scripted + replay + adversarial, with checksums | Multilingual corpus; per-stratum replay sampling |
| Capture plane | 10 % | Reads OTel traces; does not create a parallel clock | Trace schema versioned; replay for free |
| Endpointing + TTFA + m2m | 15 % | p50/p95/p99 reported with sample size; corpus-stratified | Session-level grouping; per-channel transport breakdown |
| Barge-in detection + stop | 10 % | Detect vs stop measured separately; both reported | Buffer-flush timing (local playout vs cancel) |
| False-barge rate | 10 % | Scripted (ground truth) and labeled replay reported with method | Session-outcome heuristic documented; audit cadence |
| Interrupt recovery | 10 % | Stop/ack/coherence scored separately; combined reported | LLM-judge rubric wired to exercise-04 |
| Report schema | 5 % | Includes engine revision, corpora SHAs, n per metric, cost, wall-clock | Dashboard + PR comment |
| CI gate | 5 % | Per-metric and per-stratum thresholds; blocks merge | Alerts on improvements; per-engine calibration |
| Governance / accessibility ties | 5 % | NIST/OWASP/ATLAS hooks; accessibility strata | Explicit older-adult / stutter strata |

Below 70 % is a rewrite. The two worst failures: (a) measuring TTFA from `stt.final` and claiming it includes transport (it doesn't) and (b) one aggregated "did it recover" boolean for interrupts that lets ack and coherence failures hide behind a successful stop.

## 5. Common mistakes

- **Measuring TTFA from LLM first token instead of played audio.** You will claim 500 ms and ship 1400 ms to users.
- **Ignoring local playout buffer on stop latency.** The stop command fires; the speaker keeps playing 200 ms of buffered audio; the user still hears the agent after the alleged stop.
- **No ground-truth corpus.** You cannot measure false-barge rate without labeled data. Every number you report without it is a guess.
- **Pooling languages.** Endpointing is language-dependent; one macro number hides a Chinese or Arabic regression.
- **Measuring "did it stop" and calling it "interrupt handling."** Stopping is 10 % of the problem; acknowledging and recovering coherently is the rest.
- **Using replay corpus as ground truth.** Replay has no boundaries you can trust; distributional checks only.
- **Running on calm scripted data only.** No disfluencies, no overlap, no noise — your users do not live there.
- **Alerting only on regressions.** Sudden improvements often mean the span emission dropped tail events — investigate "wins" too.
- **Hand-rolled timestamps.** If the eval harness maintains its own clock parallel to the trace, you will find a 30 ms drift two quarters in and all historical numbers are wrong.
- **Latency gates without sensitivity floors.** A ±20 ms swing at p99 on 200 turns is noise. Gate with CI widths calibrated to the sample size.

## 6. References

Standards and specifications:

- W3C WebRTC — `https://www.w3.org/TR/webrtc/`
- W3C WebRTC Statistics API — `https://www.w3.org/TR/webrtc-stats/`
- OpenTelemetry Trace Semantic Conventions — `https://opentelemetry.io/docs/specs/semconv/`
- OpenTelemetry GenAI Semantic Conventions — `https://opentelemetry.io/docs/specs/semconv/gen-ai/`

Research anchors (freely available):

- "Speaker Interruption and Turn-Taking in Human–Machine Dialogue" and the broader turn-taking literature in Interspeech / ICASSP (search by title on `https://www.isca-speech.org/archive/`)
- Silero VAD (open-source VAD used in many eval pipelines) — `https://github.com/snakers4/silero-vad`
- WebRTC VAD (Chromium) — `https://webrtc.googlesource.com/src/`

Governance / risk anchors:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`
- W3C WAI — Web Accessibility Initiative resources (for accessibility strata) — `https://www.w3.org/WAI/`

Related exercises in this module:

- exercise-01 — ASR eval (STT.final timing comes from the same trace used here)
- exercise-02 — TTS eval (TTS first-audio timing comes from the same trace)
- exercise-04 — Content eval + CI merge gate (interrupt-recovery acknowledge subscore uses the LLM-judge rubric)
- exercise-05 — Online eval (implicit-feedback signals for false-barge in production)
- exercise-06 — OpenTelemetry instrumentation (where every timestamp this harness depends on is emitted)

Related modules:

- mod-106 — VAD, turn-taking, barge-in (the system under test)
- mod-109 — Latency budget architecture (defines `t₀`/`t₁` anchors and p50/p95 targets)
- mod-110 — Multimodal input design (interleaving contract defines when a turn boundary exists)

Source-policy note. Numeric thresholds in §2.7 are starting points, not authoritative gates. W3C and OpenTelemetry specifications evolve; always resolve the links above and pin a revision at harness setup rather than trusting cached values.
