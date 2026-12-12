# exercise-01 — Deploy Silero VAD and Tune Thresholds Against a Noisy Corpus — Reference Solution

## 1. Solution overview

A voice agent's VAD is the gate between "user finished talking, respond now" and "user is still thinking, hold your reply." Ship it with defaults and you will see two failure modes, both painful:

- **False-cut**: the agent speaks over a user who was still talking (a mid-utterance breath was mistaken for an end-of-utterance silence).
- **False-trigger**: the agent processes a cough, HVAC rumble, or sidewalk noise as a user turn and either barges in on itself or produces a confident-sounding reply to nothing.

Silero VAD (`https://github.com/snakers4/silero-vad`) is the open-weights DNN VAD most production voice agents use (Pipecat, LiveKit Agents, and many Whisper preprocessors ship it as default). It is small, ONNX-portable, and runs cheaply on CPU — but its defaults are tuned for clean 16 kHz audio and generic use, not for your specific call-centre acoustics. This exercise builds the deployment + tuning loop that lands those thresholds on data.

Deliverables of the solution:

- A production-shaped Silero VAD wrapper (streaming, 16 kHz, correct chunk size).
- A **noisy evaluation corpus** spec — what to label, how to label it, and how large.
- A **threshold-sweep script** that produces a ROC-style curve for each operating knob (`speech_threshold`, `min_silence_duration_ms`, `min_speech_duration_ms`, `speech_pad_ms`).
- A recommended operating point with a documented trade-off envelope (false-cut vs. false-trigger).
- A regression harness that re-runs the sweep when the Silero model version or the acoustic profile changes.

Thresholds and numbers quoted in this document are **illustrative starting values**. Treat them as "where to begin a sweep," not production constants.

## 2. Implementation

### 2.1 Silero VAD — what it is, what it isn't

Silero VAD is a small ONNX neural VAD trained on multilingual speech + non-speech. Key properties to design against (per the Silero VAD README, `https://github.com/snakers4/silero-vad`):

- **Input**: mono PCM audio at 8 kHz or 16 kHz, `float32` in `[-1, 1]` or `int16`. Running at 16 kHz is the normal choice for voice-agent telephony and WebRTC pipelines.
- **Frame size**: expects fixed-length windows. Since Silero VAD v5, the model takes **512-sample windows at 16 kHz** (32 ms per inference) and 256-sample windows at 8 kHz; other chunk sizes are no longer accepted. See the [Silero VAD version-history wiki](https://github.com/snakers4/silero-vad/wiki/Version-history-and-Available-Models) and re-check on each upgrade.
- **Output**: a per-window scalar probability `p(speech)` in `[0, 1]`.
- **Not a diarizer, not an EoU classifier.** Silero tells you "is there speech-energy in this 32 ms window?" — it does not tell you "did the user finish a thought?" (that is exercise-02) or "whose voice is this?" (speaker diarisation).

Deployment shape in a streaming agent:

```python
# pipeline-shaped wrapper around silero_vad (illustrative).
# The library is torch.hub-loadable or usable via onnxruntime; both are supported upstream.
import numpy as np
import onnxruntime as ort

SAMPLE_RATE = 16_000
WINDOW_SAMPLES = 512        # 32 ms @ 16 kHz; verify per Silero release

class SileroVad:
    def __init__(self, model_path: str, speech_threshold: float = 0.5):
        self.sess = ort.InferenceSession(model_path, providers=["CPUExecutionProvider"])
        self.state = np.zeros((2, 1, 128), dtype=np.float32)   # Silero internal LSTM state
        self.sr = np.array([SAMPLE_RATE], dtype=np.int64)
        self.threshold = speech_threshold

    def infer(self, window: np.ndarray) -> float:
        assert window.shape == (WINDOW_SAMPLES,), window.shape
        assert window.dtype == np.float32
        p_speech, self.state = self.sess.run(
            None, {"input": window[None, :], "state": self.state, "sr": self.sr}
        )
        return float(p_speech[0, 0])
```

Notes you will debug if you skip them:

- **State is stateful.** The LSTM state carries across windows. Reset it at the start of every new audio stream (call boundary, session reset). A VAD that silently reuses a prior call's hidden state will misfire on the first few windows.
- **Window size is fixed.** If your capture produces 10 ms Opus frames (`20 × 10 ms = 200 ms` buffered), you must assemble 32 ms windows before each inference. Since v5 the model silently truncates or pads the input to the canonical length, so non-canonical windows don't error — they just produce segmentation that drifts with your actual chunk size. Assemble the window yourself.
- **Resample first.** If your capture is 48 kHz WebRTC audio, resample to 16 kHz before feeding Silero. A production-grade resampler (`torchaudio.functional.resample`, `scipy.signal.resample_poly`, or libsamplerate) is required; naive decimation introduces aliasing that Silero interprets as speech.

### 2.2 The four tuning knobs — and what each failure mode costs you

Silero is usually wrapped with a smoothing policy that holds four parameters:

| Knob | Starting value (illustrative) | What it controls | What breaks when it's wrong |
|---|---|---|---|
| `speech_threshold` | 0.5 | Minimum `p(speech)` for a window to count as speech. | Too low → HVAC + typing + lip smacks count as speech (false-trigger). Too high → soft-voiced or distant users get dropped (false-cut on quiet speakers). |
| `min_silence_duration_ms` | 500 ms | Continuous silence required before an end-of-utterance is declared. | Too low → agent cuts user who paused to think (false-cut). Too high → agent feels sluggish; perceived latency rises. |
| `min_speech_duration_ms` | 250 ms | Minimum continuous speech before a speech-start is declared. | Too low → short noises become "turns" (false-trigger). Too high → short user turns ("yes", "no", "okay") are dropped. |
| `speech_pad_ms` | 100–200 ms per side | Pre/post padding around detected speech segments, so STT gets a little lead-in and tail. | Too low → leading/trailing phonemes clipped, hurts ASR WER. Too high → wasted ASR cost; adds to perceived endpointing latency because padding is on the tail. |

Every one of these is a **trade-off, not a maximum.** The sweep in §2.4 makes the trade-off visible and lets you pick a point on it.

### 2.3 The noisy evaluation corpus

The sweep is only as good as the corpus. Spec for a minimum-viable evaluation corpus:

- **Size**: 100–300 utterances. Smaller than that and your false-cut / false-trigger rates have confidence intervals wide enough to swallow the effect you're tuning for.
- **Coverage**: four acoustic conditions, each represented roughly equally:
  1. Studio-clean 16 kHz (headset mic, quiet room).
  2. Open-office / café-ambient (background chatter at ~ −20 dB relative to speech).
  3. Car / road-noise (steady low-frequency rumble + occasional transient).
  4. Phone-line (telephony-bandwidth, 8 kHz G.711 upsampled to 16 kHz).
- **Speaker variety**: ≥ 3 speakers per condition. Include at least one soft-voiced speaker; they fail the "too-high threshold" case.
- **Pause variety**: some utterances must contain mid-utterance *pauses for thought* ≥ 500 ms, with the speaker then continuing. These are the false-cut traps.
- **Non-speech distractors**: interleave non-speech clips (coughs, typing, chair squeaks, music) so false-trigger is measurable. Label each as "non-speech."

Label schema — one JSON per utterance:

```json
{
  "utterance_id": "corpus-0042",
  "audio_path": "wavs/corpus-0042.wav",
  "sample_rate": 16000,
  "condition": "car-noise",
  "speech_segments_ms": [
    {"start": 120, "end": 1840, "note": "first clause"},
    {"start": 2410, "end": 3980, "note": "second clause, after a thinking pause"}
  ],
  "end_of_utterance_ms": 3980,
  "is_speech": true
}
```

For non-speech distractors, `speech_segments_ms: []` and `is_speech: false`. Label the audio in Audacity or ELAN, then export to this JSON. Budget: ~ 4–8 hours of labeller time for 200 utterances.

### 2.4 Threshold-sweep methodology

The sweep produces four curves, one per knob. Each curve plots the knob against the two error rates:

- **False-cut rate**: fraction of utterances where the VAD declared end-of-utterance *before* the labelled `end_of_utterance_ms`. This is the "agent interrupted me" failure.
- **False-trigger rate**: fraction of non-speech distractors where the VAD declared a speech segment at all. This is the "agent responded to nothing" failure.
- **Endpointing latency**: for correct-cut utterances, the elapsed time between the labelled `end_of_utterance_ms` and the VAD's declared end-of-utterance. A latency component of the user-perceived response time.

Sweep harness, shape:

```python
def evaluate(corpus, knob_values):
    results = []
    for threshold in knob_values["speech_threshold"]:
        for min_silence in knob_values["min_silence_duration_ms"]:
            fc, ft, lat = [], [], []
            for utt in corpus:
                decisions = run_silero(utt, threshold, min_silence)
                if utt["is_speech"]:
                    fc.append(is_false_cut(decisions, utt))
                    if not is_false_cut(decisions, utt):
                        lat.append(endpointing_latency(decisions, utt))
                else:
                    ft.append(any_speech_segment(decisions))
            results.append({
                "threshold": threshold,
                "min_silence": min_silence,
                "false_cut_rate": mean(fc),
                "false_trigger_rate": mean(ft),
                "median_latency_ms": median(lat) if lat else None,
            })
    return results
```

Grid to start with:

- `speech_threshold`: {0.3, 0.4, 0.5, 0.6, 0.7}
- `min_silence_duration_ms`: {200, 300, 500, 700, 1000}
- `min_speech_duration_ms`: {100, 250, 500}
- `speech_pad_ms`: {50, 100, 200, 400}

Run the full grid once end-to-end; then narrow to the knee of the trade-off and sweep finely. 5 × 5 × 3 × 4 = 300 configurations × 200 utterances ≈ a few CPU-hours; well within a laptop.

### 2.5 Picking an operating point — explicit trade-off

Different voice-agent products want different points on the curve:

| Route | Preferred trade-off | Why |
|---|---|---|
| Contact-centre IVR (transactional) | Low false-trigger; accept higher endpointing latency (700–1000 ms silence). | A false-trigger wastes an IVR slot and may route a call wrong. Users tolerate a slightly deliberate agent. |
| Consumer companion assistant | Low false-cut; accept higher false-trigger. | A speaker who feels interrupted drops the agent and never comes back. Occasional nonsense from noise is recoverable. |
| Hands-free automotive | Balanced; strong false-trigger suppression under road noise. | Both failure modes are user-visible. Must hold under the "car-noise" condition specifically. |
| Clinical note-taker / medical scribe | Very low false-cut; deliberately slow EoU. | Clinicians dictate with long mid-sentence thinking pauses. False-cuts truncate clinical notes — a safety issue. Frame against NIST AI RMF `MEASURE` and `MANAGE` functions (`https://www.nist.gov/itl/ai-risk-management-framework`) — this is a measurable risk with a chosen mitigation. |

Pick two numbers to commit to and defend. Example commit for a consumer companion:

```yaml
silero_vad:
  model_version: "silero-vad v4.0"        # pin version; re-sweep on upgrade
  speech_threshold: 0.4
  min_silence_duration_ms: 500
  min_speech_duration_ms: 250
  speech_pad_ms: 200
  # measured against corpus-v1 (200 utterances, four conditions)
  # false_cut_rate: 2.5%
  # false_trigger_rate: 6.8%
  # median_endpointing_latency_ms: 520
```

The three measured numbers at the bottom are the contract. If a future config drifts them by more than, say, 1 pp on false-cut, that is a release-blocker.

### 2.6 Regression harness

The sweep is not a one-off:

- **Re-sweep on Silero model upgrades.** Silero VAD has had materially different versions over its release history (see the [version-history wiki](https://github.com/snakers4/silero-vad/wiki/Version-history-and-Available-Models)); treat each upgrade as potentially shifting the confidence distribution and re-run the sweep rather than assuming previously-tuned thresholds carry over.
- **Re-sweep when acoustic profile changes.** Moving from headset WebRTC to G.711 telephony shifts the whole false-trigger curve.
- **Re-sweep when adding languages.** Silero is multilingual but performance per language is uneven; add 20–50 utterances per new language to the corpus and re-check.

Put the sweep in CI as a smoke test: load the pinned config, run against a 20-utterance mini-corpus, fail the build if false-cut or false-trigger drift from the committed values by more than a configured tolerance. The full 200-utterance sweep is a nightly or weekly job, not a per-commit one.

### 2.7 Common "why is my VAD misbehaving" diagnoses

Fixed-form list, in order of frequency:

1. **Wrong sample rate.** Silero was fed 48 kHz audio but configured for 16 kHz, or vice versa. Confidence scores look inverted.
2. **Hidden state not reset.** Previous session's state leaked; first ~ 100 ms of every call is garbage.
3. **Non-canonical window size.** Audio is passed in 10 ms or 20 ms chunks without reassembling into 32 ms Silero windows.
4. **AGC / noise suppression off (or on).** WebRTC capture usually applies AGC + noise suppression before you see the audio; Silero's trained distribution is shifted by it. Decide one way, pin it, document.
5. **Mono vs. stereo confusion.** Stereo frames fed as mono interleaved cause phantom speech-edges every other window.
6. **Threshold left at default under noisy audio.** The 0.5 default was meant for cleanish audio. Car-noise condition typically wants 0.6+; soft-speaker consumer wants 0.35–0.4.

## 3. Validation steps

A finished submission should pass each check.

1. **Wrapper streams correctly.** A Silero wrapper exists, takes 16 kHz mono float32 in canonical window sizes, carries hidden state across windows, resets on session boundary.
2. **Four knobs explicit.** Submission names and defines `speech_threshold`, `min_silence_duration_ms`, `min_speech_duration_ms`, `speech_pad_ms`. Thresholds are labelled as illustrative starting values, not constants.
3. **Corpus spec present.** The corpus spec covers ≥ 3 acoustic conditions, ≥ 3 speakers per condition, non-speech distractors, and labels mid-utterance pauses. Size ≥ 100 utterances.
4. **Sweep harness implemented.** The sweep produces at least two measured error rates (false-cut, false-trigger) and an endpointing-latency number, over a grid of ≥ 3 values per knob.
5. **Operating point committed.** The submission commits a specific config, names the route it is for, and attaches the three measured numbers as a contract.
6. **Regression hook.** Either a CI task re-runs a mini-corpus on each merge, or the submission explicitly addresses the re-sweep trigger (Silero version change, acoustic profile change, language addition).
7. **Diagnosis checklist present.** The common-misconfiguration list in §2.7 (or an equivalent) is addressed — the reviewer can see how the pipeline would be debugged.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Silero wrapper correctness | 15 % | Correct sample rate, canonical window, stateful across windows, resettable | ONNX + torch.hub both supported; AGC/noise-suppression handling documented |
| Knob taxonomy | 15 % | All four knobs named with directions of the two failure modes | Explicit "route → preferred point" table |
| Corpus spec | 20 % | ≥ 3 conditions, speaker variety, non-speech distractors, mid-pause utterances, label schema | Adds telephony G.711 condition and soft-voiced speaker; per-language sub-sweep |
| Sweep methodology | 15 % | Grid sweep, both error rates, endpointing latency | ROC-style plots per knob with 95 % CIs; knee-of-curve narrowing |
| Operating-point commit | 10 % | Pinned config with measured contract numbers | Release-blocker tolerance band specified |
| Regression / CI | 10 % | Mini-corpus smoke test or documented re-sweep trigger | Full nightly sweep + alerting on drift |
| Risk framing | 10 % | False-cut and false-trigger explicitly costed per route | NIST AI RMF `MEASURE/MANAGE` framing; clinical-safety call-out |
| Common-mistakes list | 5 % | Covers sample-rate, state, window-size, AGC, stereo, default-threshold | Each entry has a diagnostic signature |

Scoring < 70 % is a fail-and-redo. The most common sub-70 failure is sweeping only one knob or sweeping only on clean audio.

## 5. Common mistakes

- **Shipping Silero defaults.** The 0.5 threshold / 500 ms silence are *library defaults*, not product settings. They are almost always wrong for your route.
- **Sweeping on clean audio only.** Default configs look great on studio audio. The sweep exists because they fail on your real acoustics.
- **Treating `false-trigger` as free.** A false-trigger that produces an LLM reply is also an LLM token cost and a user-confusion event. Price it in.
- **No mid-utterance-pause test cases.** If your corpus only has clean short utterances, your sweep will push `min_silence_duration_ms` too low because nothing in the corpus punishes short silences.
- **Ignoring the Silero LSTM state.** This is the single most common correctness bug. Symptom: first few hundred ms of every session behave strangely.
- **Not pinning the Silero version.** A silent `pip install -U` on deploy shifts the whole curve and breaks the committed contract.
- **Running Silero at 8 kHz on 16 kHz phone-wideband audio.** Silero supports both rates but as *separate* model configurations; you have to pick one and feed audio at that rate.
- **Confusing "false-trigger" with "over-triggering".** False-trigger is non-speech → speech. Over-triggering (speech segmented into too many short pieces) is a different pathology, usually fixed by raising `min_speech_duration_ms` and padding.
- **Measuring only mean latency.** Report median and p95; p95 is what users actually feel on the "why did it take so long" complaint.
- **No regression hook.** The sweep is only useful if it keeps running. A one-off sweep decays within a model-version or two.

## 6. References

Primary — Silero VAD and the deployment surfaces that ship it:

- Silero VAD repository — `https://github.com/snakers4/silero-vad`
- Silero VAD model card / release notes — `https://github.com/snakers4/silero-vad/releases`
- Pipecat voice-agent framework (uses Silero as default VAD) — `https://github.com/pipecat-ai/pipecat`
- LiveKit Agents (uses Silero for VAD + its own turn detector) — `https://github.com/livekit/agents`

Supporting — resampling, telephony audio, and WebRTC capture pipeline:

- WebRTC voice-engine defaults (AGC + noise suppression) — `https://webrtc.googlesource.com/src`
- `torchaudio.functional.resample` — `https://pytorch.org/audio/stable/functional.html`
- G.711 telephony codec reference — ITU-T Rec. G.711 (telephony-bandwidth note, used in §2.3 corpus condition).

Related exercises:

- exercise-02 (semantic EoU) — Silero answers "is there energy here"; the semantic classifier answers "is the user *done* thinking." They compose; Silero alone is not enough.
- exercise-03 (interrupt path) — false-triggers propagate into TTS cancellation; the VAD operating point you commit here bounds the barge-in error rate there.
- exercise-04 (backchannel vs turn-grab) — a VAD threshold alone cannot tell these apart; this exercise's "min_speech_duration_ms" is a crude first filter.
- exercise-05 (turn-taking metric suite) — the metric suite built there consumes the sweep outputs from here.

Standards referenced indirectly:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework` — the `MEASURE` / `MANAGE` discipline is why the sweep produces a measured contract and a regression hook, not a one-off tuning run.
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/` — relevant when a VAD operating point is deliberately targeted (adversarial audio engineered to force false-cuts or false-triggers as a denial-of-service pattern).
- MITRE ATLAS — `https://atlas.mitre.org/` — threat-model reference for audio adversarial inputs; worth consulting when the voice agent is in a hostile environment (public kiosks, open telephony).

Source policy note. All threshold numbers, window sizes, and version-specific claims about Silero in this document are tied to the Silero VAD repository and should be re-verified on each model-version upgrade. Where this document reflects a plausible-but-unverified detail of the current Silero release (window size, hidden-state shape), the claim carries a `<!-- needs-research: ... -->` marker.
