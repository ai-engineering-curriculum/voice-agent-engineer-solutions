# exercise-02 — Semantic End-of-Utterance with a Small Classifier — Reference Solution

## 1. Solution overview

Silero VAD (exercise-01) answers "is there speech energy right now?" It does not, and cannot, answer "did the user finish a *thought*?" The two are different:

- A user who has stopped making sound for 500 ms has **acoustic silence**.
- A user who has *also* finished what they wanted to say has a **semantic end-of-utterance (EoU)**.

A silence-only VAD policy picks between two bad options: a short silence threshold (agent cuts you off mid-pause-for-thought) or a long one (agent feels sluggish). Both show up as top complaints in production voice-agent reviews. The fix is to layer a **semantic EoU classifier** on top of the acoustic VAD: a small model that reads the running ASR partial transcript (optionally with a few prosodic features) and predicts `p(user has finished thinking)` on each new partial.

Deliverables of the solution:

- A clear **EoU vs. VAD** decomposition — which signal does which job.
- A small-classifier design that is cheap to run on every partial update (≤ 20 ms budget).
- A labelling schema for an EoU corpus and the minimum size for useful training.
- A **decision policy** that blends VAD silence + semantic EoU into an endpointing decision.
- An evaluation harness with the metrics that actually move product behaviour (false-cut, false-hold, endpointing latency).

Named reference: LiveKit publishes an open-source turn detector ([`livekit/turn-detector` on Hugging Face](https://huggingface.co/livekit/turn-detector), now bundled into the main [`livekit-agents`](https://github.com/livekit/agents) SDK rather than shipped as a separate plugin) that is shaped like this pattern — a small language model predicting end-of-turn probability over the running transcript (and, in the v1 multimodal variant, also over the audio). Study it as an existing deployment of the pattern.

Thresholds and numbers quoted in this document are **illustrative starting values**.

## 2. Implementation

### 2.1 EoU vs. VAD — the clean decomposition

| Signal | Source | Answers | Latency | Failure mode |
|---|---|---|---|---|
| VAD (Silero) | Audio frames | Is there speech energy in this ~32 ms window? | ~ one frame | Mis-triggers on noise; cannot tell a pause-for-thought from a finished turn. |
| Semantic EoU | Running ASR partial transcript | Is the transcript a complete utterance? | ~ one ASR partial (tens of ms per update) | Lags audio by ASR partial latency; cannot see if the user is still *about to* speak. |

The composition that works:

- VAD declares a **candidate end-of-turn** after `min_silence_duration_ms` of acoustic silence.
- At that moment, the semantic EoU classifier reads the latest ASR partial transcript and returns `p_eou ∈ [0, 1]`.
- Policy combines the two:
  - If `p_eou > HIGH` (e.g., 0.85) → declare EoU immediately.
  - If `p_eou < LOW` (e.g., 0.3) → extend the silence window (give the user more time to finish the thought).
  - Between LOW and HIGH → wait for an additional small silence tail (e.g., 300 ms) then declare EoU.

This is a **two-signal gate**, not a replacement. Deleting the VAD causes the EoU classifier to fire on every partial; deleting the EoU reverts to the old "silence duration only" policy.

### 2.2 Classifier design — small, cheap, specific

The EoU classifier is tiny by design. A production target:

- **Input**: the running ASR partial transcript (last N tokens or last 1–2 sentences), optionally last turn's text as context.
- **Output**: scalar `p(end-of-turn)` in `[0, 1]`.
- **Latency budget**: ≤ 20 ms on CPU per call. It runs every time the ASR emits a partial update (10–20 Hz).
- **Size**: ≤ 50 M parameters. Larger is unnecessary and burns latency.

Three realistic architectures, in order of increasing capability:

1. **Logistic regression on hand-features.** Features: `ends_with_hesitation_token` ("uh", "um", "er"), `ends_with_discourse_marker` ("and", "so", "but", "because"), `ends_with_numeral_without_unit` ("four thirty [and...]"), `last_token_is_sentence_terminator` (period/question in ASR formatted output), `trailing_token_count`, `partial_token_count`. Cheap, interpretable, 30 lines of code. Baseline that beats "silence only" for many routes.
2. **Distilled small transformer.** A sub-billion-parameter transformer fine-tuned for end-of-turn prediction over the running transcript; runs comfortably on CPU per partial. LiveKit's open turn detector is a concrete example, fine-tuned from the Qwen2.5-0.5B-Instruct causal LM to predict the probability of an end-of-turn token (per [livekit/turn-detector on Hugging Face](https://huggingface.co/livekit/turn-detector)).
3. **Prompted LLM as EoU oracle.** A frontier LLM with a tight system prompt ("Is this a complete utterance? yes/no plus probability"). Too slow (hundreds of ms) for the inner loop, but useful as an *offline* labelling oracle to bootstrap the training set in §2.3.

For the worked solution, start with (1) as baseline, measure, then decide whether (2) justifies the training/ops overhead.

Hand-feature logistic regression — reference shape:

```python
# Illustrative. Feature engineering is dominated by domain-specific stopword lists.
HESITATION_TOKENS = {"uh", "um", "er", "hmm", "ah"}
DISCOURSE_CONJUNCTIONS = {"and", "but", "so", "because", "if", "or", "then"}

def features(partial_text: str, last_vad_silence_ms: int) -> dict:
    tokens = partial_text.strip().lower().split()
    if not tokens:
        return {"len": 0}
    last = tokens[-1].strip(".,;:!?")
    return {
        "len": len(tokens),
        "ends_with_hesitation": last in HESITATION_TOKENS,
        "ends_with_conjunction": last in DISCOURSE_CONJUNCTIONS,
        "ends_with_numeral_bare": last.isdigit(),
        "ends_with_terminator": partial_text.rstrip().endswith((".", "?", "!")),
        "has_question_word_lead": tokens[0] in {"what","who","when","where","why","how","is","are","can","could","would"},
        "last_vad_silence_ms": last_vad_silence_ms,
    }

def p_eou(features: dict, weights: dict) -> float:
    # trained offline; weights["intercept"] + sum(weights[k]*features[k])
    z = weights["intercept"]
    for k, v in features.items():
        if k in weights:
            z += weights[k] * (1.0 if isinstance(v, bool) and v else (0.0 if isinstance(v, bool) else v))
    return 1 / (1 + math.exp(-z))
```

Interpretability bonus: when the classifier fires wrong, you can *print the features* and immediately see why. A transformer classifier returning 0.73 tells you nothing; a logistic-regression feature vector telling you `ends_with_conjunction=True, len=4` tells you "the user said 'I'd like to go and' — do not cut them off."

### 2.3 Training / labelling

Minimum-viable labelled set:

- **Size**: 2,000–5,000 partial-transcript snapshots with EoU labels. Smaller than that and a learned classifier doesn't beat the hand-features baseline.
- **Source**: capture ASR partials from a few hundred recorded dialog turns in your domain. For each partial, assign a label:
  - `1` if the full final transcript at that point matches the partial (i.e., the user did stop here), and the next event in the dialog was an assistant response.
  - `0` if the user continued speaking beyond this partial.
- **Hard negatives**: deliberately label partials that end with discourse conjunctions / hesitations as `0`. These are the ones the baseline gets wrong.
- **Hard positives**: short definitive turns ("yes", "no", "okay", "four thirty please") labelled `1`.

Bootstrap trick: if you don't yet have thousands of labels, use an LLM as a labelling oracle (approach 3 in §2.2) over a few thousand partials, then spot-check a 10 % sample manually. This is a known-weakness pattern — the oracle has its own biases — but it gets you an initial training set fast. Flag in your submission that the training set has oracle-labels and that production decisions should re-sweep against human labels.

### 2.4 Decision policy — the full endpointing state machine

A clean way to reason about endpointing is a four-state machine driven by the two signals:

```
               VAD says: speech           VAD says: silence (< min_silence)       VAD says: silence (≥ min_silence)
state=LISTENING ────────────►  LISTENING ────────────►                     ────────────►  CHECK_EOU
                (user talking)              (short pause)                                    │
                                                                                             │
                                                                        p_eou(partial) ──────┤
                                                                                             │
                                                                  ├── p_eou > HIGH ─► END_OF_TURN
                                                                  ├── p_eou < LOW  ─► EXTEND_SILENCE (state → LISTENING_WITH_HOLD)
                                                                  └── LOW ≤ p_eou ≤ HIGH ─► wait extra tail → END_OF_TURN
```

States:

- `LISTENING`: default. VAD has speech; no decision pending.
- `CHECK_EOU`: VAD just crossed the `min_silence_duration_ms` boundary; run the classifier.
- `LISTENING_WITH_HOLD`: classifier says "not done"; silence window is extended by an additional `extend_silence_ms` (e.g., 500 ms) before the next check.
- `END_OF_TURN`: endpoint declared; emit `user_utterance_final` to the LLM.

Starting parameters:

- `min_silence_duration_ms = 500` (from exercise-01 operating point).
- `HIGH = 0.85`, `LOW = 0.30`.
- `extend_silence_ms = 500` (so a hesitation adds 500 ms of patience, not infinite).
- Max two `LISTENING_WITH_HOLD` extensions per turn, then force endpoint. Otherwise users who trail off get stranded.

The point of the HIGH/LOW band is to avoid chattering across the boundary: once you declared "not done" at 0.4, you wait a tail before reconsidering.

### 2.5 Evaluation metrics

Three metrics move product behaviour; report all three.

| Metric | Definition | Target direction |
|---|---|---|
| **False-cut rate** | Fraction of user turns where endpoint was declared before the true semantic end. Measured against a labelled eval set. | Lower is better; this is the "agent interrupted me" failure. |
| **False-hold rate** | Fraction of turns where the endpoint was *not* declared promptly after the user finished (waited > N × `min_silence` after true EoU before declaring). | Lower is better; this is the "agent feels slow" failure. |
| **Endpointing latency** | Median / p95 time from true semantic EoU to declared endpoint. | Lower is better, up to the point where false-cut rises. |

False-cut and false-hold are the two inevitable failure modes. They trade. The semantic EoU classifier is worth deploying iff it moves one without proportionally raising the other.

Minimum reporting: a table of three configurations:

- `vad-only` baseline (exercise-01 operating point, no EoU classifier).
- `baseline + hand-feature EoU` (approach 1).
- `baseline + small-transformer EoU` (approach 2, if trained).

Each row: `false_cut_rate`, `false_hold_rate`, `median_latency_ms`, `p95_latency_ms`. The improvement claim is meaningful only if you can show both error rates move in the right direction simultaneously, or one moves significantly while the other holds flat.

### 2.6 Where this fails — and what to do

Known weak spots for semantic-only EoU classifiers:

- **Code-switching mid-utterance.** A multilingual speaker switches language; a monolingual classifier fails. Mitigation: multilingual training data; LiveKit's turn detector, for example, ships a multilingual variant covering 14 languages ([docs.livekit.io/agents/logic/turns/turn-detector](https://docs.livekit.io/agents/logic/turns/turn-detector/)).
- **Domain drift.** A classifier trained on general dialog won't catch "schedule a cardiology follow-up for ..." as incomplete-with-trailing-slot. Mitigation: a small amount of in-domain fine-tuning data (a few hundred labelled turns usually suffices).
- **Latency spikes from the ASR.** If the ASR partial updates slow down under load, the classifier runs on stale text; endpoint latency balloons. Mitigation: alert on partial-interval percentiles; fall back to VAD-only when the ASR is degraded.
- **Backchannels disguised as turns.** "mm-hm" from the user during assistant TTS looks like a complete short utterance; the classifier may over-fire and cause spurious barge-ins. See exercise-04 — backchannel classification is a separate concern, not an EoU concern.
- **Hostile input.** An attacker crafting audio that produces ASR partials ending in false terminators can force early endpoints and shorten effective user turns, a lightweight DoS pattern. Model against MITRE ATLAS (`https://atlas.mitre.org/`) and treat the EoU classifier as an attack surface, not a trusted oracle.

## 3. Validation steps

1. **Decomposition stated.** The submission names VAD and semantic EoU as distinct signals with distinct latencies and failure modes; they are composed, not conflated.
2. **Classifier design explicit.** The submission picks an architecture (hand-feature LR, small transformer, or prompted LLM), states its latency budget, and justifies the choice against the inner-loop constraint.
3. **Features / inputs named.** Either the feature list is enumerated (LR case) or the tokenizer + input context window is specified (transformer case).
4. **Labelling schema present.** EoU labels are defined operationally (did the user continue after this partial?), with a plan for at least 2 k labels, hard negatives, hard positives, and a note on oracle-labelled vs. human-labelled subsets.
5. **State machine defined.** The LISTENING → CHECK_EOU → LISTENING_WITH_HOLD → END_OF_TURN flow is specified with named thresholds and a bound on extensions-per-turn.
6. **Three metrics reported.** False-cut, false-hold, endpointing latency measured against at least two configurations.
7. **Failure modes acknowledged.** Code-switching, domain drift, ASR partial-latency, backchannel confusion, hostile input are each acknowledged with a mitigation or an explicit "out of scope here."

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Signal decomposition | 15 % | VAD vs EoU table with latencies and failure modes | Explicit "delete each and see what breaks" framing |
| Classifier design | 20 % | Architecture chosen with latency budget and parameter-count bound | Hand-feature baseline provided as interpretability floor; multilingual consideration |
| Training / labelling | 15 % | ≥ 2 k labels; hard-neg / hard-pos classes; oracle-labelled caveat | In-domain fine-tune plan; labeller-agreement sampling |
| Endpointing policy | 20 % | Four-state machine with HIGH/LOW thresholds and bounded extensions | Explicit chattering-avoidance design; fallback to VAD-only on ASR degradation |
| Evaluation metrics | 15 % | False-cut + false-hold + latency reported on ≥ 2 configurations | p95 reported alongside median; configurations include hand-feature and small-transformer |
| Failure-mode awareness | 10 % | Code-switch, domain drift, ASR latency, backchannel, hostile input each named | MITRE ATLAS threat-model citation for hostile input |
| Reference to LiveKit / Pipecat prior art | 5 % | Named as a comparable deployment | Architecture comparison against the published turn-detector plugin |

Scoring < 70 % is a fail-and-redo. The most common sub-70 failure: replacing the VAD with the EoU classifier instead of composing them.

## 5. Common mistakes

- **Deleting the VAD.** Semantic EoU without an acoustic gate fires on every partial and over-endpoints when the user is still talking — because the ASR partials update continuously. Keep the VAD as the gate, not the signal.
- **Running the classifier on every ASR partial regardless of VAD.** Burns CPU; pointless when the user is clearly still talking.
- **Treating `p_eou = 0.5` as a single threshold.** Produces chattering (fire, retract, fire, retract) across the boundary. Use a HIGH/LOW band.
- **Unbounded `LISTENING_WITH_HOLD`.** A classifier that keeps saying "not done" strands users who trailed off. Cap the extensions.
- **Oracle-label leakage.** If you train on LLM-oracle labels and evaluate on LLM-oracle labels, you learn the LLM's biases. The eval set must have a human-labelled subset.
- **No multilingual consideration.** Training on English-only dialog data produces a classifier that under-fires on any speaker of another language, which is a fairness concern beyond a performance one.
- **No fallback when ASR is degraded.** The classifier depends on partial transcripts. If the ASR is slow or wrong, the classifier must gracefully degrade, not amplify the problem.
- **Confusing EoU with speaker turn-taking.** EoU is about the user's current utterance. Turn-taking also considers whether the assistant has the floor, backchannels, etc. See exercises 04 and 05.
- **Not treating the classifier as an attack surface.** An adversary who can shape ASR partial text (via crafted audio or injected text in the input stream) can force spurious endpoints. Model against MITRE ATLAS / OWASP ML Top 10.

## 6. References

Primary — existing deployments of the pattern and ASR-partial contracts:

- LiveKit Agents repository (semantic turn detector plugin) — `https://github.com/livekit/agents`
- Pipecat framework (composable VAD + EoU + ASR pipeline) — `https://github.com/pipecat-ai/pipecat`
- OpenAI Realtime API — turn_detection and transcription events — `https://platform.openai.com/docs/guides/realtime`
- Deepgram / AssemblyAI streaming transcript shape — `https://developers.deepgram.com/docs/streaming-api` / `https://www.assemblyai.com/docs/`

Supporting — small-model / distillation references for classifier choice:

- DistilBERT (small transformer encoder lineage) — `https://arxiv.org/abs/1910.01108`
- Sentence-level punctuation restoration (related task, similar classifier shape) — generic literature; cite against your own training set.
- Silero VAD (the acoustic gate this classifier is composed with) — `https://github.com/snakers4/silero-vad`

Related exercises:

- exercise-01 (Silero VAD tuning) — provides the acoustic gate; this exercise composes on top.
- exercise-03 (interrupt path) — the endpoint declared here triggers the LLM turn; wrong endpoint has downstream cancel/truncate cost.
- exercise-04 (backchannel vs turn-grab) — "mm-hm" partials that look like short complete utterances need a different gate.
- exercise-05 (turn-taking metric suite) — evaluates this classifier end-to-end with the broader turn-taking metrics.

Standards referenced indirectly:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework` — `MEASURE` function: the three metrics in §2.5 are the specific "measure" artifacts for this component.
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/` — the EoU classifier is an ML component; it has the usual ML risk surface (poisoned training labels, evasion via crafted input, model inversion is less relevant here).
- MITRE ATLAS — `https://atlas.mitre.org/` — audio-adversarial threat model; relevant for the "hostile input" failure mode.

Source policy note. Implementation specifics for the LiveKit turn-detector plugin (architecture, training-data specifics, multilingual coverage) are stated directionally and marked `<!-- needs-research: ... -->` where unverified in this document. Numeric thresholds are illustrative starting values; the real numbers are produced against your own eval set.
