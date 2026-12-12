# exercise-05 — Author a Turn-Taking Metric Suite with Reference Labels — Reference Solution

## 1. Solution overview

Exercises 1–4 produced a VAD, a semantic EoU gate, a barge-in path, and a backchannel-vs-turn-grab classifier. Each has a local evaluation. This exercise builds the **shared, end-to-end measurement surface** that lets you tell, from recorded conversations alone, whether the whole turn-taking system is getting better or worse over time.

The deliverable is not a model — it is a **metric suite with a reference-label schema**:

- A label schema for recorded dialogs that captures everything the metrics need to reference against.
- A set of ~ 8–10 metrics covering the user-perceived failure modes (false-cuts, missed interrupts, delayed endpoints, over-eager cancels, etc.) plus the component-level metrics those failures decompose into.
- A reference-label dataset spec (how big, how balanced, who labels).
- An evaluation harness that scores a recorded production trace against the labels and emits the metric suite.
- A **release gate**: which metrics block a release, which are informational.

All thresholds and counts in this document are **illustrative starting values**.

## 2. Implementation

### 2.1 Why "turn-taking" needs its own metric suite

The individual components each have local metrics (VAD false-cut rate, classifier precision/recall, barge-in latency). None of them directly correspond to the complaints a product team actually hears:

- "The agent cuts me off."
- "The agent doesn't stop when I try to say something."
- "The agent feels slow after I stop talking."
- "The agent interrupts itself when I just make a sound."

Each complaint is a **turn-taking-level** failure that can be caused by several components. A metric suite that only reports component-level numbers cannot tell you which complaint is going up. Hence this exercise.

### 2.2 Reference-label schema

Label each recorded dialog at the event level. One JSON file per dialog session:

```json
{
  "session_id": "sess-2026-11-04-0017",
  "sample_rate": 16000,
  "audio_path": "wavs/sess-2026-11-04-0017.wav",
  "duration_ms": 92340,
  "events": [
    {"t_ms":     0, "type": "assistant_turn_start", "text": "Hi — how can I help today?"},
    {"t_ms":  2100, "type": "assistant_turn_end"},
    {"t_ms":  2780, "type": "user_turn_start"},
    {"t_ms":  2780, "type": "user_speech_segment_start"},
    {"t_ms":  5120, "type": "user_speech_segment_end"},
    {"t_ms":  5120, "type": "user_turn_end", "text": "I'd like to change my appointment."},
    {"t_ms":  5680, "type": "assistant_turn_start", "text": "Sure, let me pull that up..."},
    {"t_ms":  6940, "type": "user_vocalisation_start", "class": "backchannel", "lexical": "mm-hm"},
    {"t_ms":  7210, "type": "user_vocalisation_end"},
    {"t_ms":  9100, "type": "user_turn_start"},
    {"t_ms":  9100, "type": "barge_in_target", "note": "user starts talking during assistant TTS"},
    {"t_ms":  9100, "type": "user_speech_segment_start"},
    {"t_ms": 11450, "type": "user_speech_segment_end"},
    {"t_ms": 11450, "type": "user_turn_end", "text": "Actually, make it for Thursday."},
    {"t_ms": 11450, "type": "assistant_turn_end", "reason": "barged_in", "truncated_at_ms": 9140}
  ]
}
```

Event types (and the operational definition of each):

| Event | Definition |
|---|---|
| `assistant_turn_start` / `assistant_turn_end` | First sample of assistant audio played / last sample played. `reason` on `end` ∈ {`natural`, `barged_in`}. |
| `user_turn_start` / `user_turn_end` | User semantically begins / ends a turn. End is after a plausible EoU — not an acoustic silence boundary. |
| `user_speech_segment_start` / `user_speech_segment_end` | Acoustic onset / offset of a continuous speech segment. Multiple segments per turn are allowed (mid-utterance thinking pauses). |
| `user_vocalisation_start` / `user_vocalisation_end` | A short vocalisation during the assistant's turn. `class` ∈ {`backchannel`, `turn_grab`}, from exercise-04's definitions. |
| `barge_in_target` | At this timestamp, the ideal system *should* have initiated a barge-in. |
| Optional: `assistant_tts_chunk_start` / `..._end` | Fine-grained TTS chunk boundaries, if available. Needed only for component-level audio-truncation-accuracy metrics. |

Labelling conventions:

- Timestamps in **ms** relative to session start. Integer.
- A `user_turn` may contain multiple `user_speech_segment`s (thinking pauses). That is the key feature the VAD-alone evaluation can't model.
- A `user_vocalisation` is distinct from a `user_turn`. A backchannel is a vocalisation but not a turn. A turn-grab is both.
- `truncated_at_ms` on an `assistant_turn_end` with `reason: barged_in` captures the audible prefix length (what the user actually heard) — this is what exercise-03's truncation algorithm should match.

### 2.3 Dataset construction

- **Size**: 200–500 labelled sessions, averaging ≥ 60 s each. Smaller sets produce metric confidence intervals wider than the production effects you want to detect.
- **Coverage**: four route × acoustics strata, each represented:
  1. Studio-clean consumer agent.
  2. Noisy in-car / mobile.
  3. Telephony (G.711 narrowband).
  4. Contact-centre with high-tempo multi-turn flow.
- **Dialog diversity**: must include sessions with each of: a mid-utterance thinking pause ≥ 500 ms, a true barge-in (turn-grab during TTS), a backchannel during TTS, a false-trigger (noise segmented as speech), and a long monologue turn.
- **Labeller agreement**: 10 % of sessions dual-labelled; agreement reported as per-event-type Cohen's κ (or equivalent; event-based agreement is subtler than per-frame). κ ≥ 0.75 on `user_turn_start/end` and on vocalisation classes before the dataset is treated as stable.
- **Versioning**: the dataset is **version-pinned** (`v1`, `v2`, ...). Metrics are reported against a specific dataset version. Changing the corpus without bumping the version is a reporting bug.

### 2.4 The metric suite

Ten metrics, grouped by what failure they measure.

**User-perceived turn-taking metrics** (release-blocking):

| Metric | Definition | Target direction |
|---|---|---|
| `false_cut_rate` | Fraction of `user_turn`s where the system emitted an assistant response before `user_turn_end`. | Lower. Release-blocking. |
| `missed_interrupt_rate` | Fraction of `barge_in_target` events where the system did not stop assistant audio within 300 ms. | Lower. Release-blocking. |
| `endpointing_latency_ms` | Median and p95 time from labelled `user_turn_end` to system-declared end-of-turn. | Lower; floor set by VAD + EoU. |
| `spurious_cancel_rate` | Fraction of assistant turns ended with `reason=barged_in` but no overlapping user turn in labels (system cancelled itself for no reason — a VAD false-trigger during TTS that got classified as turn-grab). | Lower. Release-blocking. |
| `backchannel_misfire_rate` | Fraction of labelled `user_vocalisation(class=backchannel)` that caused a cancel. | Lower. Not release-blocking at low rates; blocking above a product-defined ceiling. |

**Component-level diagnostic metrics** (informational):

| Metric | Definition | Points at |
|---|---|---|
| `vad_speech_recall` | Fraction of `user_speech_segment`s detected by the VAD. | Exercise-01 tuning. |
| `vad_nonspeech_precision` | Fraction of system-declared speech segments that corresponded to a labelled speech segment. | Exercise-01 tuning. |
| `eou_classifier_lift` | Reduction in `false_cut_rate` vs. VAD-only baseline when the semantic EoU classifier is enabled. | Exercise-02 value. |
| `truncation_accuracy_ms` | Mean absolute error between labelled `truncated_at_ms` and system's actual truncation point in ms. | Exercise-03 correctness. |
| `turngrab_f1` | F1 on labelled `user_vocalisation(class=turn_grab)` predictions. | Exercise-04 quality. |

Two things this list deliberately does **not** include:

- **Word Error Rate.** This is an ASR metric. It belongs in exercise-05 of mod-103, not here. Turn-taking metrics operate on event boundaries, not transcribed words.
- **"User satisfaction."** Not operationalisable from recorded audio; needs explicit human eval or product surveys. Out of scope for this suite.

### 2.5 Scoring harness

The harness consumes two inputs:

- The reference-labels JSON (§2.2).
- A **system trace**: a parallel event log produced by the pipeline during the same session, with system-declared events (`system.user_speech_start`, `system.turn_endpointed`, `system.response_cancel_fired`, `system.assistant_turn_start/end`, ...). Instrument the pipeline to emit these.

For each session, the harness aligns system events to labelled events and computes each metric. Aggregation is over sessions, weighted by session count unless stated. Report per-metric 95 % bootstrap CIs; a point estimate alone invites over-interpretation.

Shape (illustrative):

```python
def score_session(reference_events, system_events) -> dict:
    return {
        "false_cut": compute_false_cut(reference_events, system_events),
        "missed_interrupt": compute_missed_interrupt(reference_events, system_events),
        "endpointing_latency_ms": compute_endpointing_latency(reference_events, system_events),
        "spurious_cancel": compute_spurious_cancel(reference_events, system_events),
        "backchannel_misfire": compute_backchannel_misfire(reference_events, system_events),
        "vad_speech_recall": compute_vad_speech_recall(reference_events, system_events),
        # ... etc
    }

def aggregate(scores, dataset_version) -> dict:
    out = {}
    for metric in METRIC_SET:
        samples = [s[metric] for s in scores if s[metric] is not None]
        out[metric] = {
            "median": statistics.median(samples),
            "p95": percentile(samples, 95),
            "ci95_low": bootstrap_ci(samples, 0.025),
            "ci95_high": bootstrap_ci(samples, 0.975),
            "n": len(samples),
        }
    out["_dataset_version"] = dataset_version
    return out
```

Design decisions worth explicit defence:

- **Per-session then aggregate**, not per-event. Avoids one long chatty session dominating the mean.
- **Bootstrap CIs**, not parametric. Metric distributions are heavy-tailed; bootstrap is robust.
- **Dataset version in the output.** A silent data refresh is the most common cause of "metrics look different and we don't know why."

### 2.6 Release gate

The release gate uses the user-perceived metrics in §2.4 against the committed baseline from the previous release. A candidate release is gated on:

| Metric | Gate (illustrative) |
|---|---|
| `false_cut_rate` | ≤ baseline × 1.05. (Allow 5 % relative regression at most; the agent interrupting users is a user-trust failure.) |
| `missed_interrupt_rate` | ≤ baseline × 1.05. |
| `spurious_cancel_rate` | ≤ baseline + 0.5 pp (absolute, because the base rate is already low). |
| `endpointing_latency_ms` (p95) | ≤ baseline + 50 ms. (Hard-coded floor; latency matters.) |
| `backchannel_misfire_rate` | ≤ product-defined ceiling (e.g., 3 %). Not necessarily tied to baseline — once below ceiling, treat as informational. |

Failing any gate requires: (a) acknowledgment in the release notes, (b) sign-off from a named owner. Do not make the gate "advisory"; "advisory" gates get ignored.

Store the committed baseline alongside the dataset version (`metrics-v3-dataset-v1.json`). A new release's metric set is diffed against the pinned baseline, not against yesterday's run.

### 2.7 Running the suite in production

The metric suite is useful in two modes:

1. **Pre-release**: run against the reference-label corpus. Gate the release.
2. **Post-deploy**: run continuously against sampled production sessions. You do not have ground-truth labels for every production session — but you can:
   - Sample 1 % of sessions for human labelling (ongoing dataset growth).
   - Compute system-side telemetry versions of the metrics that don't require labels (e.g., proxy `false_cut_rate` with "fraction of user turns followed by `response.cancel` + user resumption"). These proxies are noisier but trendable.
   - Alert on drift: if the proxy `false_cut_rate` jumps 20 % week-over-week, trigger a labelling sprint on recent samples.

Production proxies and labelled metrics must be clearly distinguished in dashboards. Treating a proxy as if it were ground truth is a slow way to miss a real regression.

### 2.8 Framing against NIST AI RMF

The metric suite is the project's `MEASURE` artefact for the turn-taking subsystem, in NIST AI RMF (`https://www.nist.gov/itl/ai-risk-management-framework`) terms:

- **MAP**: the five user-perceived failure modes are the risks.
- **MEASURE**: the ten metrics operationalise them.
- **MANAGE**: the release gate forces a decision when any metric regresses.
- **GOVERN**: dataset versioning, labeller agreement, and named-owner sign-off give an auditable trail.

This framing is worth making explicit in the submission — it is exactly the discipline the RMF describes, applied to a voice-agent-specific component.

## 3. Validation steps

1. **Schema defined.** The label schema lists event types, their operational definitions, timestamp conventions, and the `user_turn` vs. `user_speech_segment` distinction.
2. **Dataset spec present.** Size (≥ 200 sessions), coverage strata, dialog-diversity requirements, labeller-agreement protocol, and dataset versioning.
3. **Ten metrics defined.** Five user-perceived (blocking) and five component-level (diagnostic), each with an operational definition and a target direction. WER and "user satisfaction" are explicitly excluded with reasons.
4. **Scoring harness shape present.** Per-session scoring + bootstrap-CI aggregation + dataset-version tagging in the output.
5. **Release gate specified.** Per-metric gate thresholds, named owner, no "advisory" gates. Committed baseline mechanism described.
6. **Production mode addressed.** Pre-release vs. post-deploy modes; proxy metrics vs. labelled metrics are distinguished.
7. **NIST AI RMF framing explicit.** MAP / MEASURE / MANAGE / GOVERN tie-in; the suite is the project's audit-trail for turn-taking risks.
8. **Common-mistakes list present.** The submission addresses the typical ways this kind of metric suite rots (dataset drift, proxy drift, metric sprawl, etc.).

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Label schema | 20 % | Event types with operational definitions; turn vs. segment distinction | Fine-grained TTS-chunk boundaries supported; vocalisation sub-classes |
| Dataset spec | 15 % | Size, strata, diversity, κ, versioning | Explicit hard-case subsets (thinking pauses, false-triggers, long monologues) |
| Metric set | 20 % | Ten metrics, split blocking/diagnostic; WER / "satisfaction" excluded with reason | Bootstrap CIs; per-metric target directions |
| Scoring harness | 10 % | Per-session then aggregate; dataset version tagged in output | Reproducibility: seed, pinned dependencies |
| Release gate | 15 % | Per-metric thresholds; named-owner sign-off; no advisory gates | Baseline file format + diff reporting |
| Production mode | 10 % | Proxy vs. labelled metrics distinguished; drift alert mechanism | Sampling budget + labelling cadence named |
| RMF framing | 5 % | MAP/MEASURE/MANAGE/GOVERN tied to the suite | Explicit audit-trail retention policy |
| Common mistakes | 5 % | ≥ 5 named failure modes for the metric suite itself | Each with a diagnostic signature |

Scoring < 70 % is a fail-and-redo. The most common sub-70 failure: a metric suite that only reports component-level metrics (recall, F1, latency) and has no user-perceived blocking metrics.

## 5. Common mistakes

- **Component metrics only.** Reporting VAD recall and classifier F1 without any user-perceived metric means you cannot answer "is the thing getting better for users?"
- **No dataset versioning.** Changing the eval corpus silently shifts all the numbers. Pin the dataset; bump the version when you change it.
- **Point estimates without CIs.** A 1 pp improvement on 100 sessions is noise. Bootstrap CIs are not optional.
- **Advisory gates.** Gates that "warn" but don't block get ignored. A gate that is sometimes blocking and sometimes advisory is worse than no gate.
- **Proxy metrics treated as ground truth.** Post-deploy proxy metrics are useful for trend detection, not absolute levels. Label every dashboard as proxy or labelled.
- **Labeller agreement unmeasured.** If two labellers can't reproduce each other's labels, every metric built on those labels inherits the noise.
- **Dataset without hard cases.** A corpus with no thinking pauses, no backchannels, and no barge-ins measures the easy path. Hard cases must be over-represented relative to their production frequency.
- **"User satisfaction" smuggled in.** Satisfaction belongs in product-survey data, not in this suite. If you want it, measure it explicitly; don't paint it onto `false_cut_rate`.
- **No link to component exercises.** The diagnostic metrics must be explicit about which exercise produces the component they measure — otherwise a regression has no owner.
- **Running the suite only pre-release.** Production conditions drift (new ASR version, new acoustics). Continuous labelling + drift alerts are needed.
- **Per-event aggregation.** A 300-event session can dominate an otherwise 10-event session. Aggregate per-session.
- **Treating `endpointing_latency_ms` as "lower is always better."** Pushed too low, false-cut explodes. Latency is traded, not minimised.

## 6. References

Primary — label schemas and dialog-event corpora for prior-art shape:

- Switchboard dialog act annotation (classical reference; turn-taking labels have analogues) — Jurafsky, Shriberg & Biasca, *Switchboard SWBD-DAMSL Shallow-Discourse-Function Annotation Coders Manual, Draft 13* (1997), `https://web.stanford.edu/~jurafsky/ws97/manual.august1.html`.
- LiveKit Agents instrumentation hooks (production trace shape analogue) — `https://github.com/livekit/agents`
- Pipecat observability hooks — `https://github.com/pipecat-ai/pipecat`
- OpenAI Realtime API event log shape — `https://platform.openai.com/docs/guides/realtime`

Supporting — bootstrap CI and dataset-versioning patterns:

- Efron & Tibshirani, "An Introduction to the Bootstrap" (bootstrap CI reference).
- Hugging Face Datasets versioning convention — `https://huggingface.co/docs/datasets`

Related exercises:

- exercise-01 (Silero VAD tuning) — produces `vad_speech_recall`, `vad_nonspeech_precision`.
- exercise-02 (semantic EoU) — produces `eou_classifier_lift`; this suite is where that lift is reported.
- exercise-03 (interrupt path) — produces `truncation_accuracy_ms`, contributes to `missed_interrupt_rate`.
- exercise-04 (backchannel classifier) — produces `turngrab_f1`, contributes to `backchannel_misfire_rate`.

Standards referenced directly:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework` — the MAP/MEASURE/MANAGE/GOVERN mapping in §2.8 is explicit.
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/` — metric-suite tampering (e.g., silent dataset replacement, proxy drift) is in-scope as an integrity concern.
- MITRE ATLAS — `https://atlas.mitre.org/` — threat-model reference for adversarial inputs that would deliberately move the production proxy metrics without moving user experience (gaming the gate).

Source policy note. Metric thresholds (5 % relative, 50 ms absolute, 3 % backchannel ceiling) are illustrative; real thresholds are a product decision and should be set by the team owning the user experience. Dataset sizes (200–500 sessions) are a rule-of-thumb floor; the correct size is "large enough that per-metric 95 % CIs are narrower than the regression size you want to detect."
