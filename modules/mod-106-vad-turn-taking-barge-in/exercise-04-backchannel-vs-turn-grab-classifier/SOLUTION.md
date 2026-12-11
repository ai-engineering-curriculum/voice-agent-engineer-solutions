# exercise-04 — Backchannel vs. Turn-Grab Classifier — Reference Solution

## 1. Solution overview

While the assistant is speaking, the user may make a sound. That sound can mean two very different things:

- **Backchannel** — "mm-hm", "yeah", "right", "okay", a short laugh. The user is signalling *I'm listening, keep going.* The correct agent behaviour is **do nothing**: do not stop the TTS, do not cancel the LLM, do not re-acknowledge.
- **Turn-grab** — "wait", "no actually", "stop, stop", "hold on, the address is…". The user is taking the floor. The correct agent behaviour is the full barge-in path from exercise-03.

A VAD (exercise-01) alone cannot distinguish these — both are speech energy. Routing every user vocalisation into the interrupt path produces the "agent gets jumpy and keeps cutting itself off" failure. Routing none of them produces the "agent ignored me" failure. The goal of this exercise is a **backchannel vs. turn-grab classifier** that sits between the VAD-fired `speech_started` and the interrupt path.

Deliverables of the solution:

- A principled feature set that discriminates the two classes using cheap signals available in the first 300–500 ms of the user's vocalisation.
- A **small classifier** (logistic regression or small neural) runnable in ≤ 20 ms.
- A **labelled corpus** spec with a grounded label schema (what counts as a backchannel vs. a turn-grab).
- A **decision policy** with the asymmetric cost structure both failure modes imply.
- An evaluation harness measuring per-class precision/recall, confusion-matrix costs, and latency.

Numbers in this document are **illustrative starting values**.

## 2. Implementation

### 2.1 The two classes, operationally defined

Labels only have meaning if you can replay a clip and reliably assign one. Working definitions:

| Class | Operational definition |
|---|---|
| **Backchannel** | A vocalisation the user does not intend to end the assistant's turn. Typically: short (< ~ 800 ms), lexically one of {"mm-hm", "uh-huh", "yeah", "yep", "okay", "right", "I see", "oh", "wow", or a small laugh}, prosodically flat or affirming, and the user does *not* continue speaking after it. |
| **Turn-grab** | A vocalisation the user does intend to take the floor. Typically: longer, lexically contentful (contains at least one open-class content word: a verb, a noun, a question word), or prosodically rising / emphatic, and the user *does* continue speaking afterwards. |

A third class exists but is handled upstream (exercise-01):

- **Non-speech** (cough, HVAC rumble, a door slam): neither backchannel nor turn-grab; filtered out by the VAD's `speech_threshold` + `min_speech_duration_ms`.

**The ground-truth label is behavioural, not acoustic.** The definition of a backchannel is "user did not continue past this vocalisation"; a lexically-identical "yeah" that is followed by "...actually wait, change that" is a turn-grab, because the user *did* continue. That looks like label leakage from the future, but it is in fact what the classifier is trying to predict from the first few hundred ms of the sound: is this sound going to be followed by more speech from the user?

### 2.2 Features — what you can actually read in 300 ms

The classifier runs during the first 300–500 ms of the vocalisation, before the user has finished. It cannot use "duration of the completed utterance" because the utterance isn't completed yet. The features it *can* use:

| Feature | Signal | Cost to compute |
|---|---|---|
| `is_lexically_backchannel_token` | ASR partial is in the backchannel lexicon ({"mm-hm", "uh-huh", "yeah", ...}). | One hash lookup. |
| `contains_content_word` | ASR partial contains at least one verb/noun/question-word per a small open-class list. | One pass over partial tokens. |
| `partial_token_count` | Number of tokens in the ASR partial. Backchannels are usually 1 token; turn-grabs ≥ 2 by this point. | Counter. |
| `pitch_contour_direction` | Rising pitch suggests a question / turn-grab; flat/falling suggests backchannel. Computed from a short pitch extractor on the audio buffer. | ~ 5–10 ms with a cheap pitch estimator. |
| `energy_envelope` | Short, decaying envelope ≈ backchannel; sustained or rising envelope ≈ turn-grab. | ~ 1 ms. |
| `time_since_assistant_tts_last_chunk_ms` | Users often backchannel *during* assistant speech, turn-grab happens more often at pauses. Weak signal but adds. | Timestamp subtraction. |
| `assistant_turn_duration_so_far_ms` | Very short assistant turns rarely elicit mid-turn backchannels; long ones (> 4 s) do. | Timestamp subtraction. |
| `is_during_assistant_pause` | User started speaking during an inter-chunk TTS pause (`> 150 ms` without audio). Weak-to-moderate turn-grab signal. | Boolean. |

Lexicon shape:

```python
BACKCHANNEL_LEXICON = {
    "mm", "mm-hm", "mhm", "uh-huh", "uh", "huh", "yeah", "yep", "yup",
    "okay", "ok", "right", "sure", "oh", "ah", "wow", "nice", "exactly",
    "hm", "hmm", "cool", "gotcha", "got it", "sounds good", "mkay",
}

CONTENT_WORD_HINT = {
    # verbs
    "wait", "stop", "hold", "go", "change", "cancel", "say", "repeat",
    # question words
    "what", "why", "who", "when", "where", "how", "which",
    # negation that usually starts a turn-grab
    "no", "not", "nope",
    # discourse starts that imply more to follow
    "actually", "but", "listen", "sorry",
}
# NB: "no" alone is ambiguous — a soft "no" can be a backchannel. The classifier learns
# the context; the hint list is a feature, not a rule.
```

The hint lists are deliberately short. Treat them as feature inputs, not as if-then production rules.

### 2.3 Classifier architectures

Three tiers, same ladder as exercise-02:

1. **Logistic regression on hand-features.** Interpretable, 20 lines, runs in microseconds. Beats "always cancel" and "never cancel" baselines on most data.
2. **Small MLP (one hidden layer, ~ 32 units) on hand-features + partial-token embeddings.** Modest lift over (1) if your dataset is large enough (~ 5 k labels).
3. **Small transformer encoder over the raw ASR partial, concatenated with acoustic features.** Overkill for the task; use only if the hand-feature baseline plateaus at unacceptably low precision.

Starting choice: (1), with weights trained offline from a labelled corpus.

```python
def classify_backchannel_or_turngrab(feats, weights) -> dict:
    # z = w · features; sigmoid; threshold.
    z = weights["intercept"]
    for k, v in feats.items():
        if k in weights:
            z += weights[k] * (float(v) if not isinstance(v, bool) else (1.0 if v else 0.0))
    p_turngrab = 1 / (1 + math.exp(-z))
    return {"p_turngrab": p_turngrab, "features": feats}
```

### 2.4 Labelling corpus

- **Size**: 2,000–5,000 user vocalisations during assistant speech. Smaller sets produce classifiers dominated by the lexicon alone.
- **Collection**: play back recorded sessions; for each user vocalisation that overlaps an assistant TTS span, extract the audio clip and the ASR partial text *as it existed 300 ms into the vocalisation*.
- **Labelling rule (behavioural)**: label `turn_grab` if the user continued speaking past the vocalisation and that continuation changed the assistant's subsequent behaviour (new transcript content, assistant replanned, etc.); label `backchannel` otherwise.
- **Class balance**: typically ~ 70 % backchannels, ~ 30 % turn-grabs in natural dialog; up-sample turn-grabs if the base rate makes recall measurements noisy.
- **Hard cases to over-sample**: short "no" that is a backchannel to a yes/no question; short "wait" that is a true turn-grab; laughter that is sometimes one, sometimes the other.

Labeller agreement check: 10 % of the corpus labelled by two annotators; Cohen's κ ≥ 0.75 before trusting the labels. Below that, the task definition is probably ambiguous and the submission needs a sharper label schema before training.

### 2.5 Decision policy — asymmetric costs

The two errors are not equally bad:

| Prediction → Truth | Behaviour | Cost |
|---|---|---|
| Classifier says **turn-grab**, truth is **turn-grab**. | Assistant cancels, user is heard. | Zero (correct). |
| Classifier says **backchannel**, truth is **backchannel**. | Assistant keeps talking, user feels heard. | Zero (correct). |
| Classifier says **turn-grab**, truth is **backchannel** (false-cut). | Assistant cancels unnecessarily; user said "mm-hm" and the agent stopped. "The agent got startled." | Moderate — breaks flow, user has to repeat themselves or wait for agent to recover. |
| Classifier says **backchannel**, truth is **turn-grab** (missed interrupt). | Assistant keeps talking over the user. | **High — the keep-talking bug from exercise-03.** |

The asymmetry means the operating-point threshold should be **biased toward predicting turn-grab** (lower `p_turngrab` threshold). Starting point: declare turn-grab when `p_turngrab ≥ 0.35` (i.e., only confidently-backchannel vocalisations are let through without interrupting).

A product can tune this depending on the TTS style:

- **Short, information-dense TTS** (IVR confirmations): high penalty on missed interrupts; threshold lower (0.30).
- **Long, conversational TTS** (storytelling, companion agent): higher penalty on false-cuts because users backchannel often; threshold higher (0.45–0.5).

### 2.6 Integration into the interrupt path

The classifier sits between the VAD's `speech_started` event and the interrupt handler from exercise-03:

```
VAD speech_started
       │
       ▼
collect first ~300 ms of user audio + ASR partial
       │
       ▼
classifier → p_turngrab
       │
       ├── p_turngrab < threshold ─► it's a backchannel
       │                              - log it (telemetry; you want these counted)
       │                              - do NOT cancel TTS
       │                              - optionally: inject a *very* light acknowledgement timer
       │                                (if the user emits several backchannels, the assistant
       │                                 may want to slow down or pause for input, but that's
       │                                 a pacing feature, not a barge-in)
       │
       └── p_turngrab ≥ threshold ─► it's a turn-grab
                                      - fire the exercise-03 barge-in handler
                                      - record classifier outputs with the barge-in event
```

Important: **the classifier decision must be fast or it defeats itself.** If you wait 500 ms to classify, the user has been talking for half a second with the agent still playing — the keep-talking bug reappears. Budget: classification decision must land within ~ 250–300 ms of `speech_started`. That bounds your ASR-partial wait and your feature-compute time.

If the classifier can't decide confidently within 300 ms, **default to turn-grab** (cancel). The cost of the false-cut is strictly lower than the cost of the missed interrupt; use the asymmetry as a tie-break.

### 2.7 Evaluation metrics

Report four numbers:

| Metric | Why |
|---|---|
| Per-class **precision** and **recall** for turn-grab. | Precision = fraction of fired cancels that were justified. Recall = fraction of true turn-grabs that fired a cancel. Recall matters more given the asymmetric cost. |
| **False-cut rate on backchannels**. | How often did "mm-hm" cause a cancel? |
| **Missed-interrupt rate**. | How often did a true turn-grab fail to cancel? The headline metric for user harm. |
| **Decision latency**. | Median and p95 time from `speech_started` to classifier output. Must be under the 300 ms budget. |

Confusion-matrix-with-costs reporting:

```
                          truth=backchannel   truth=turn-grab
predicted=backchannel      TN                 FN (missed interrupt) ← expensive
predicted=turn-grab        FP (false-cut)     TP
```

A submission that reports only accuracy has not engaged with the asymmetric cost; reject on that basis alone.

### 2.8 Edge cases and known-weak input

- **Multi-backchannel bursts** ("mm-hm, mm-hm, mm-hm"): each is a backchannel individually, but three in a row *might* signal the user is losing patience. Out of scope for the classifier itself; belongs in a pacing / affect-aware policy layer.
- **Laughter**: usually backchannel-like, but a sharp sarcastic laugh followed by "no actually" is a turn-grab. The classifier will get these wrong; count laughter as its own feature so it can be reviewed post-hoc.
- **Code-switching / non-English users**: the lexicon approach fails directly; multilingual backchannel lexicons must be curated per language, and prosodic features matter more. Flag this explicitly; do not pretend an English-only classifier generalises.
- **Hearing-impaired users** using louder, longer vocalisations as backchannels: label noise. Case-by-case; document in the dataset as a hard-case subset.
- **Adversarial audio**: an attacker can craft audio that triggers the lexicon but has turn-grab content, or vice-versa. Model against MITRE ATLAS (`https://atlas.mitre.org/`); do not treat the classifier as a security control.

## 3. Validation steps

1. **Classes operationally defined.** Backchannel and turn-grab have behavioural definitions (what the user did next), not purely lexical ones.
2. **Feature set explicit.** At least five of the features from §2.2 are named with their signal direction; non-lexical features (prosody, energy, timing) are present, not lexicon-only.
3. **Classifier choice justified.** The submission picks an architecture, states its latency budget, and justifies the tier against dataset size.
4. **Corpus spec present.** ≥ 2 k labels, class balance addressed, hard-case over-sampling, labeller-agreement check.
5. **Asymmetric cost acknowledged.** The submission explicitly treats missed-interrupt as more expensive than false-cut and biases the operating threshold accordingly.
6. **Integration path named.** The classifier sits between VAD `speech_started` and the exercise-03 handler, with a hard decision-latency budget and a default-to-turn-grab fallback when under-confident.
7. **Four metrics reported.** Precision, recall (for turn-grab), false-cut rate, missed-interrupt rate, decision latency.
8. **Edge cases enumerated.** Multi-backchannel bursts, laughter, code-switching, hearing-impaired users, adversarial input — each noted with a mitigation or explicit out-of-scope marker.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Class definitions | 10 % | Behavioural, not purely lexical | Explicit laughter / code-switching sub-classes |
| Feature set | 15 % | ≥ 5 features, mix of lexical + prosodic + timing | Pitch-contour feature with a named extractor |
| Classifier architecture | 15 % | Named tier with latency budget | Hand-feature baseline + MLP ablation reported |
| Labelling corpus | 15 % | ≥ 2 k labels, class balance addressed, κ reported | Hard-case subsets explicitly oversampled |
| Cost asymmetry | 15 % | Missed-interrupt > false-cut; threshold biased accordingly | Per-route threshold selection (short-TTS vs long-TTS) |
| Integration path | 15 % | Classifier gates exercise-03 handler with 300 ms budget and default-to-turn-grab fallback | Telemetry field for classifier output attached to every interrupt event |
| Metrics reporting | 10 % | Precision + recall + false-cut + missed-interrupt + latency | Confusion-matrix-with-costs; p95 latency |
| Edge cases | 5 % | ≥ 4 enumerated with mitigations | Adversarial / fairness framing against MITRE ATLAS / NIST AI RMF |

Scoring < 70 % is a fail-and-redo. The most common sub-70 failure is treating the problem as a pure lexicon-match ("is the first token in {'mm-hm', 'yeah', 'okay'}?"), which ignores prosody and the "lexically-identical token that is actually a turn-grab" case.

## 5. Common mistakes

- **Lexicon-only classifier.** "If the first partial token is 'mm-hm' → backchannel" fails on any speaker who mumbles "mm-hm" at the start of a complaint. Prosody and continuation behaviour matter.
- **Symmetric cost assumption.** Reporting accuracy rather than per-class recall hides the fact that the expensive error (missed interrupt) is rare but costly.
- **Waiting too long to decide.** A perfectly-accurate classifier that takes 1 s is worse than a 90 %-accurate one that takes 250 ms; the latter ships, the former produces the keep-talking bug.
- **Default to backchannel when uncertain.** Wrong default given the cost asymmetry. Default to turn-grab.
- **Ignoring the ASR partial.** Most of the lift over acoustic-only comes from reading the first one or two ASR tokens. If your pipeline doesn't pass partials to the classifier, fix the pipeline first.
- **Training on balanced data without noting the production prior.** Production dialogs have ~ 70 % backchannels; a classifier trained on 50/50 will over-fire. Either match the prior or reweight.
- **No labeller-agreement measurement.** If two labellers can't agree whether a given "yeah" is a backchannel or a turn-grab, no classifier can. Measure κ before training.
- **Lexicon only in English.** Backchannel tokens vary strongly across languages (Japanese *aizuchi* is a whole different register). English-only lexicon should be flagged as a fairness limitation.
- **Treating the classifier as a security control.** A malicious user can craft audio to force either class. If your system relies on correct classification for safety, add a second control.
- **Not logging classifier outputs.** You will not be able to retrain the classifier without the feature vectors and decisions of production traffic. Log them from day one.

## 6. References

Primary — datasets, dialog corpora, and existing production patterns:

- Pipecat framework (composable interrupt + backchannel policy surfaces) — `https://github.com/pipecat-ai/pipecat`
- LiveKit Agents (publishes turn-taking primitives relevant to this classifier) — `https://github.com/livekit/agents`
- Switchboard dialog act annotation scheme (classical reference for backchannel labelling) — Jurafsky, Shriberg & Biasca, *Switchboard SWBD-DAMSL Shallow-Discourse-Function Annotation Coders Manual, Draft 13* (1997), `https://web.stanford.edu/~jurafsky/ws97/manual.august1.html`.

Supporting — small-classifier / prosody references:

- Librosa pitch extractors (`pyin`, `yin`) — `https://librosa.org/doc/latest/feature.html`
- Praat-based feature extraction (if used) — `https://www.fon.hum.uva.nl/praat/`
- DistilBERT / tiny-transformer encoder lineage (if tier-3 architecture is chosen) — `https://arxiv.org/abs/1910.01108`

Related exercises:

- exercise-01 (Silero VAD tuning) — upstream; the VAD's false-trigger rate caps the classifier's input hygiene.
- exercise-02 (semantic EoU) — the classifier here is the *mirror* problem: EoU is "is the user done?"; this is "did the user even start a new turn?"
- exercise-03 (interrupt path) — the classifier gates that handler; decisions here are observed there.
- exercise-05 (turn-taking metric suite) — "false-cut on backchannel" and "missed interrupt" land in the metric suite dashboard.

Standards referenced indirectly:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework` — `MEASURE` and `MANAGE`: the cost-asymmetric reporting here is exactly the RMF discipline of measuring the risk that matters and managing to it.
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/` — small-classifier evasion is a relevant threat; the classifier is not a security control.
- MITRE ATLAS — `https://atlas.mitre.org/` — audio-adversarial threat framing.

Source policy note. Lexicon lists, feature choices, and threshold values are illustrative and route-specific; production values are produced by the corpus + sweep process described here. Claims about Switchboard dialog act labelling are tied to the published corpus; verify against the specific SwDA tag you reference when you adopt it.
