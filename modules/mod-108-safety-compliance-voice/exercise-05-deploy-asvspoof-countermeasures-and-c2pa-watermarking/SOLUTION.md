# exercise-05 — Deploy ASVspoof Countermeasures and C2PA Watermarking — Reference Solution

## 1. Solution overview

A voice agent sits between two integrity problems:

- **Inbound integrity.** When a caller claims identity by voice (voice-authenticated login, voiceprint verification) the system must reject *synthetic* or *replayed* speech. The research community's canonical benchmark and detector family comes from the **ASVspoof challenge series** — ASVspoof 2015, 2017, 2019, 2021, and ASVspoof5 (2024). An **anti-spoofing countermeasure (CM)** is the model that scores a candidate utterance as `bona fide` vs `spoof`; it is deployed either upstream of or combined with the Automatic Speaker Verification (ASV) model.
- **Outbound integrity.** When the agent speaks (TTS, voice clone) it produces audio that could be mistaken for a real person's voice. **C2PA** (Coalition for Content Provenance and Authenticity) provides a standard for attaching signed, machine-readable provenance manifests to media. The EU AI Act Article 50(2) obligation to mark synthetic audio (see exercise-03) and the FCC's 2024 ruling on AI-generated voices (see exercise-01) both pressure deployers to adopt a marker like C2PA plus an in-band audio watermark for lossy channels.

This solution:

1. Builds an **inbound CM pipeline** — ASVspoof-style anti-spoofing with scoring, thresholding, and integration with the voiceprint-auth flow.
2. Builds an **outbound provenance pipeline** — C2PA manifest attached to TTS output, plus an in-band audio watermark for telephony/streaming paths where metadata will not survive.
3. Covers deployment-time concerns: equal error rate (EER), tandem detection cost function (t-DCF), threshold tuning, model refresh cadence, and watermark robustness tests.
4. Gives validation steps, a rubric, and common mistakes.

A key framing: **CM and ASV are not the same model**. ASV answers "is this speaker who they claim to be?" CM answers "is this speech real or synthesized?" Both must pass for a voice-auth decision. In the ASVspoof literature this is called a *tandem* system, scored jointly by **t-DCF** (ASVspoof 2019 onward).

<!-- verify-at-runtime: ASVspoof challenge metrics, dataset packaging, and the C2PA specification evolve. Verify the ASVspoof5 (2024) baselines and the latest C2PA spec version before shipping. -->

## 2. Implementation

### 2.1 Anti-spoofing landscape — what ASVspoof actually measures

Each ASVspoof challenge targets a particular attack class:

| Challenge | Year | Attack class | Primary metrics |
|---|---|---|---|
| ASVspoof 2015 | 2015 | Synthetic speech + voice conversion | EER |
| ASVspoof 2017 | 2017 | Replay attacks (physical access) | EER |
| ASVspoof 2019 | 2019 | TTS + VC (logical access, LA) + Replay (physical access, PA) | EER, t-DCF |
| ASVspoof 2021 | 2021 | LA + PA + DeepFake (DF; speech-only, no ASV scenario) | EER, t-DCF |
| ASVspoof 5 | 2024 | New LA + voice-conversion attacks + speaker adaptation; unified DF scenario | EER, min-tDCF |

**Deployment reality.** No shipped voice agent evaluates against all five corpora; pick the attack class that matches the deployment:

- **Call-center voice login over PSTN** → LA (logical access) + DF (deepfake); ASVspoof 2019/2021/5 LA splits are the right benchmark.
- **In-person voice unlock on a device** → PA (physical access/replay); ASVspoof 2019/2021 PA splits.
- **Voice biometric used for both** → tandem test on both LA and PA.

### 2.2 CM architecture

A production CM is a classifier that takes audio frames as input and produces a score in [0,1]. The two baseline architectures the ASVspoof community has converged on:

- **Feature-based, light classifier.** LFCC or CQCC features fed into GMM or a shallow network. Fast; interpretable; used as a baseline in ASVspoof 2019.
- **End-to-end deep neural.** RawNet2, AASIST, or Whisper/SSL-finetuned CM. Higher accuracy, especially on unseen attack types, at the cost of GPU inference.

A reasonable deployment choice:

- **Primary CM:** AASIST or RawNet2 (end-to-end over raw waveform, SE-style attention). Trained on ASVspoof 2019/2021 LA train split, validated on dev split, measured on the eval split *and* a deployment-specific attack corpus.
- **Secondary (cheap) CM:** LFCC+GMM for a budget check at ingress — rejects obvious attacks before invoking the primary CM.

Threshold selection is covered in §2.4.

### 2.3 CM pipeline — code sketch

```python
# cm_pipeline.py — ASVspoof-style countermeasure, deployment-grade.

from __future__ import annotations
import numpy as np
import torch
from dataclasses import dataclass

@dataclass
class CMDecision:
    bona_fide_score: float        # [0, 1], higher = more likely genuine
    threshold: float
    accept: bool
    model_version: str
    latency_ms: int

class CMFrontend:
    """Audio ingress: resample, high-pass, length-normalise."""
    def __init__(self, target_sr: int = 16000, target_sec: float = 4.0):
        self.target_sr = target_sr
        self.target_sec = target_sec

    def __call__(self, pcm: np.ndarray, sr: int) -> torch.Tensor:
        if sr != self.target_sr:
            pcm = _resample(pcm, sr, self.target_sr)
        n = int(self.target_sec * self.target_sr)
        pcm = _pad_or_trim(pcm, n)
        return torch.from_numpy(pcm).unsqueeze(0).float()

class CM:
    """End-to-end anti-spoof model (e.g., AASIST)."""
    def __init__(self, weights_path: str, device: str = "cuda"):
        self.net = _load_aasist(weights_path).to(device).eval()
        self.device = device
        self.version = _probe_version(weights_path)

    @torch.inference_mode()
    def score(self, x: torch.Tensor) -> float:
        logits = self.net(x.to(self.device))              # [1, 2]
        probs = torch.softmax(logits, dim=-1)[0]
        return float(probs[1])                             # P(bona fide)

class Gate:
    """Tandem gate: CM must pass BEFORE ASV runs."""
    def __init__(self, cm: CM, threshold: float):
        self.cm = cm
        self.frontend = CMFrontend()
        self.threshold = threshold

    def decide(self, pcm: np.ndarray, sr: int) -> CMDecision:
        import time
        t0 = time.perf_counter()
        x = self.frontend(pcm, sr)
        score = self.cm.score(x)
        decision = CMDecision(
            bona_fide_score=score,
            threshold=self.threshold,
            accept=score >= self.threshold,
            model_version=self.cm.version,
            latency_ms=int((time.perf_counter() - t0) * 1000),
        )
        return decision
```

Integration with voiceprint auth:

```python
async def voice_auth(caller_id: str, utterance_pcm, sr) -> AuthResult:
    cm_decision = cm_gate.decide(utterance_pcm, sr)
    audit_log("cm.decision", caller_id=caller_id, **cm_decision.__dict__)

    if not cm_decision.accept:
        return AuthResult.reject(reason="cm_fail", cm=cm_decision)

    asv_score = await asv_service.score(caller_id, utterance_pcm, sr)
    audit_log("asv.score", caller_id=caller_id, score=asv_score)

    if asv_score < ASV_THRESHOLD:
        return AuthResult.reject(reason="asv_mismatch", cm=cm_decision, asv=asv_score)

    return AuthResult.accept(cm=cm_decision, asv=asv_score)
```

Two deployment invariants:

- **CM runs first.** An ASV score on a spoofed utterance may look reasonable; only the CM is sensitive to synthesis artefacts.
- **Both signals are logged on every attempt.** When a legitimate user is rejected, the triage team needs both scores to decide whether to retrain, re-threshold, or re-enroll.

### 2.4 Threshold tuning — EER and t-DCF

**Equal Error Rate (EER).** The operating point where false-accept rate equals false-reject rate. Convenient single number, but it does not account for the downstream ASV; use it only during model selection.

**Tandem Detection Cost Function (t-DCF).** Proposed in ASVspoof 2019 (Kinnunen et al., *Interspeech 2018*, *Odyssey 2018*). t-DCF jointly scores the CM and ASV under an application-specific cost model:

```
tDCF(τ_cm) = C_miss · P_target · P_cm,miss(τ_cm) · P_asv,miss
            + C_fa   · P_spoof  · P_cm,fa(τ_cm)   · P_asv,fa,spoof
```

Where `P_target`/`P_spoof` are prior probabilities of a legitimate vs spoof attempt, `C_miss`/`C_fa` are miss and false-accept costs, and `P_asv,*` are the paired ASV error rates. The minimum of this cost over `τ_cm` yields **min-tDCF**, the operating threshold that minimises overall cost.

For a call-center deployment:

- `P_target = 0.99`, `P_spoof = 0.01` is a plausible starting prior (most callers are legitimate).
- `C_miss = 1`, `C_fa = 10` reflects a policy that a legitimate user being rejected is less damaging than a spoof being accepted (because the legitimate user can fall back to a second factor).
- Resulting threshold is roughly where false-accept rate on the spoof distribution is one-tenth of false-reject rate on the bona-fide distribution.

Compute min-tDCF on a **held-out evaluation set that matches deployment conditions**:

- Phone-quality (µ-law, 8 kHz) resampled from 16 kHz samples.
- Deepfake attack types that are current (RVC, XTTS, voice-clone-as-a-service outputs), not only the ASVspoof 2019 LA training attacks.
- Channel diversity across cell + VoIP + landline.

**Refresh cadence.** Re-tune threshold on new eval data **quarterly** or on a 10 % drift in the operating point, whichever is first. Deepfake capability is a moving target; a frozen threshold tuned in 2023 is unsafe in 2026.

### 2.5 Dataset handling and model refresh

- **Primary training set:** ASVspoof 2019 LA + ASVspoof 2021 LA + ASVspoof 5 training splits (release-by-release). Use the official partitions; never train on eval data.
- **Augmentation:** Add deployment-condition augmentation — telephony codec (G.711 µ-law, Opus at 8–24 kbit/s), room impulse responses, additive noise. Without this, EER on the training set is optimistic by 2× or more in deployment.
- **Deployment eval set:** A **separately collected** internal corpus of (a) recorded bona-fide calls (with consent), (b) attack samples generated by the deepfake tools you actually see in incidents. The ASVspoof eval set is a floor, not a replacement.
- **Model card:** Publish the CM's intended use, training data, measured EER/min-tDCF on each eval split, known failure modes, and a refresh cadence. (NIST AI RMF "Measure" and "Govern" functions both point to model cards as an operational artefact.)

### 2.6 Outbound integrity — C2PA pipeline

The Coalition for Content Provenance and Authenticity (C2PA) specification defines how to attach cryptographically signed provenance assertions to media. For audio, the manifest is stored in the container (e.g., `WAV` INFO chunk, `MP3` ID3, `MP4` moov metadata). For raw streaming audio (PSTN µ-law, raw Opus RTP), there is no container and no place to put the manifest — this is where an **in-band audio watermark** is the only option.

The practical deployment has two layers:

1. **C2PA manifest.** Attached to any audio artefact that will leave the system as a file (prompts, voicemail, generated clips, training data).
2. **Perceptual audio watermark.** Embedded in the TTS waveform before transcoding. Designed to survive µ-law transcoding, Opus re-encode, and ≥ one cascade of each.

### 2.7 C2PA manifest — what goes in it

A minimum TTS provenance manifest:

```json
{
  "claim_generator": "Acme-TTS/1.4.2 (c2pa-rs/0.35.0)",
  "assertions": [
    {
      "label": "stds.schema-org.CreativeWork",
      "data": {
        "author": [{ "@type": "Organization", "name": "Acme Lending, Inc." }],
        "creator": "acme-tts-model:v1.4.2:voice-jordan",
        "dateCreated": "2026-02-01T18:11:04Z"
      }
    },
    {
      "label": "c2pa.actions",
      "data": {
        "actions": [
          {
            "action": "c2pa.created",
            "softwareAgent": { "name": "Acme-TTS", "version": "1.4.2" },
            "digitalSourceType":
              "http://cv.iptc.org/newscodes/digitalsourcetype/trainedAlgorithmicMedia"
          }
        ]
      }
    },
    {
      "label": "com.acme.voiceagent",
      "data": {
        "deployment_id": "voice-agent-eu-prod-07",
        "model_version": "acme-tts-model:v1.4.2",
        "voice_id": "voice-jordan",
        "utterance_hash_sha256": "9b3cfc…"
      }
    }
  ],
  "signature_info": {
    "signing_cert_sn": "02:a3:…",
    "signed_at": "2026-02-01T18:11:04Z"
  }
}
```

Three things to internalise:

- `digitalSourceType` of `trainedAlgorithmicMedia` is the IPTC vocabulary term for AI-generated content; this is the field that external verifiers read to answer "is this synthetic?"
- The signing certificate anchors trust — a verifier only trusts the manifest if the cert chains to a trust list it recognises. Use a certificate from a C2PA-recognised authority (AdobeTrustLab, Microsoft, Truepic, etc.) or a self-signed cert with a published trust policy if operating in a closed ecosystem.
- `utterance_hash_sha256` lets a downstream verifier compare the audio bytes to the manifest — if a manifest is reattached to a different audio file, the hash no longer matches.

### 2.8 C2PA signing — code sketch (using `c2pa-rs` via Python bindings)

```python
# c2pa_sign.py — attach a C2PA manifest to a TTS output.

from c2pa import Reader, Builder, SigningAlg, create_signer

def sign_tts_output(audio_path: str, manifest: dict, cert_path: str, key_path: str) -> str:
    signer = create_signer(
        certs=open(cert_path).read().encode(),
        private_key=open(key_path).read().encode(),
        alg=SigningAlg.ES256,
    )
    out_path = audio_path.replace(".wav", ".c2pa.wav")
    builder = Builder(manifest)
    builder.sign_file(signer, audio_path, out_path)
    return out_path


def verify_tts_output(signed_path: str) -> dict:
    reader = Reader.from_file(signed_path)
    return reader.json()
```

The `c2pa-rs` crate (Rust, with Python bindings via `python-c2pa`) is the reference implementation maintained by the C2PA project.

### 2.9 In-band perceptual watermark

For telephony, broadcast, and streaming paths where metadata will be stripped, embed a watermark in the waveform itself.

Design requirements:

- **Imperceptible.** No audible change to human listeners at normal playback levels. ITU-R BS.1116-style listening tests are the gold-standard check.
- **Robust to codec cascades.** Survive at least one µ-law round-trip (PSTN) and one Opus re-encode at 8–24 kbit/s.
- **Carries a small payload.** 32–64 bits is sufficient to encode a provenance ID that indexes back into the C2PA manifest database.
- **Blind-detectable.** The decoder does not need the original audio.

Reference watermark families:

- **Spread-spectrum / echo-hiding (classical).** Robust to lossy coding; well understood; patent landscape is cleaner than some alternatives.
- **Neural audio watermarks (research-grade).** Meta's AudioSeal (2024) and WavMark (2023) are open-source neural watermarks that report higher robustness than classical spread-spectrum or echo-hiding techniques at comparable payloads (on the order of tens of bits per second). Validate each paper's published robustness tables against your own codec stack before adopting.

A production pipeline embeds a watermark whose payload is the `utterance_hash_sha256` prefix from the C2PA manifest — this keeps the two provenance layers tied together. A verifier can:

1. Recover the watermark payload from a captured audio clip.
2. Look up the matching manifest in the provenance database.
3. Verify the audio hash against the manifest.
4. Decide "synthetic — Acme Lending TTS, call X, 2026-02-01."

### 2.10 TTS pipeline integration

```
┌───────────────────┐    manifest    ┌──────────────┐
│ TTS inference     │ ─────────────▶ │ C2PA signer  │
│ (text → waveform) │                └──────┬───────┘
│                   │                       │
│                   │ waveform              ▼
│                   │ ─────────▶ ┌───────────────────┐
└───────────────────┘            │ Watermark embed   │
                                 └──────┬────────────┘
                                        │ watermarked waveform
                                        ▼
          ┌──────────────────────────────────────────────┐
          │ Delivery                                     │
          │  ├── File (WAV/MP3/MP4) — manifest + WM      │
          │  ├── Telephony (µ-law transcoded) — WM only  │
          │  └── Streaming (Opus/WebRTC) — WM only       │
          └──────────────────────────────────────────────┘
```

The watermark lives in the waveform; the manifest rides along for file-shaped deliveries and lives in the provenance database for stream-shaped deliveries.

Operationally:

- The TTS process never emits an unmarked waveform. A pre-send check in the delivery layer refuses to ship audio for which the watermark energy detector returns below a threshold.
- The manifest is written to the provenance DB **at generation time**, not at play time — otherwise a crashed delivery leaves orphan audio with no record.
- A sampling pipeline pulls 1 % of production TTS outputs daily and runs the verifier end-to-end. Alerts fire on verification failures.

### 2.11 Compliance alignment

The inbound CM and outbound C2PA/watermark pipelines support, but do not substitute for, the regulatory obligations covered in earlier exercises:

- **EU AI Act Art. 50(2)** (exercise-03) requires synthetic audio to be marked in a machine-readable format. C2PA manifests are the leading candidate; perceptual watermarks are the fallback for streaming channels.
- **EU AI Act Art. 50(4)** deep-fake disclosure obligation is *orthogonal* to marking — the deployer must *also* disclose in human-readable form.
- **FCC 24-17** (exercise-01) brings AI voices into the TCPA's artificial-voice regime; marking does not replace the TCPA's consent and opener disclosures.
- **NIST AI 600-1** (Generative AI Profile) MEASURE and GOVERN functions call for provenance and authenticity practices; the C2PA + watermark pipeline is a direct implementation.

### 2.12 Decision rationale

**Why run CM before ASV, not after.** ASV scores on cloned speech can look reasonable (that's the point of a good clone). Only the CM is sensitive to synthesis artefacts. Running ASV first wastes work on attack samples and, worse, biases error analysis — an ASV-false-accept on a cloned utterance looks like an ASV problem until you reproduce with CM scoring.

**Why t-DCF, not just EER.** EER treats miss and false-accept symmetrically. In voice auth the asymmetry matters — a false accept is a dollar-transfer and a reportable incident; a false reject is a user being asked for a fallback factor. t-DCF lets you encode that asymmetry as a cost model and operate at the minimum-cost point.

**Why both C2PA and a perceptual watermark.** C2PA manifests die at the first container-stripping transcoding; most real distribution paths do this (phone, radio, screen-record-then-upload). A perceptual watermark survives transcoding but carries a tiny payload. Using them together gives both rich metadata (in files that retain it) and robust base provenance (everywhere else).

**Why bind the watermark payload to the manifest hash.** Without the binding, an attacker can lift the watermark payload from a legitimate clip and replay it on a different audio file. Binding to `utterance_hash_sha256` means a verifier can detect the tampering.

**Why publish a model card for the CM.** A deployed CM is a regulated decision system. Model cards are the artefact that lets external review (regulators, partners, customers) see what the model was trained on, what its error rates are, and under what conditions it is expected to fail. Publishing it is also the cheapest form of accountability.

## 3. Validation steps

1. **Baseline CM metrics.** Reproduce EER and min-tDCF on ASVspoof 2019 LA eval using the chosen CM architecture. Document numbers in the model card. Acceptance is dependent on the model family chosen; a reasonable production bar for AASIST-class models is **≤ 1.0 % EER** on the ASVspoof 2019 LA eval set, but match this to the challenge-reported baselines.
2. **Deployment-condition eval.** Build an internal eval set of 500+ bona-fide calls and 500+ attack samples spanning current deepfake tools. Report EER and min-tDCF on this set. Target: EER within 2× of the ASVspoof number. If the gap is wider, augmentation is insufficient.
3. **Threshold calibration.** Pick the operating point using the application cost model (§2.4). Document `P_target`, `P_spoof`, `C_miss`, `C_fa`, and the resulting threshold.
4. **CM latency.** Measure 99th-percentile inference latency on production hardware. Target: < 200 ms on a single audio buffer so the tandem auth decision fits in a conversational turn.
5. **Tandem drill.** Replay 100 attack samples through the live auth path. Measure (a) CM rejects, (b) ASV scores on CM-passed attacks, (c) overall accepted-by-auth rate. Target: ≤ 0.1 % attack-accept rate.
6. **C2PA manifest end-to-end.** Generate 100 TTS outputs. Verify each manifest signs correctly, hash matches the audio, and the signing cert chains to the configured trust anchor. Target: 100 %.
7. **Watermark robustness.** Embed watermark in 100 TTS outputs. For each: pass through µ-law transcode, Opus 8 kbit/s encode, one cascade of each, and 30 s of added background noise at −20 dB SNR. Measure payload-recovery rate. Target: ≥ 95 % after the µ-law round-trip; ≥ 90 % after each Opus cascade; ≥ 85 % after noise.
8. **Imperceptibility.** Run a small BS.1116-style listening test (≥ 5 trained listeners) on watermarked vs reference clips. Median score difference ≤ 0.5 on a 5-point grade scale.
9. **Verification pipeline.** Capture a watermarked clip, play it through a speaker, re-record through a microphone. Run the full verifier (watermark payload + manifest DB lookup + hash check). Expected: the recapture test may fail hash-match but should recover the watermark payload most of the time; document the realistic recovery rate.
10. **Model-card review.** Have an independent reviewer read the CM model card and the TTS model card; accept if every section (data, training, eval, known failure modes, refresh cadence) is populated with current data.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| CM architecture | 10 % | Candidate chose AASIST/RawNet2 or equivalent SOTA; documented choice | Primary + secondary CM; budget-aware ingress |
| Dataset discipline | 10 % | Train / eval split respected; no eval leakage | Deployment-condition eval set separately maintained |
| Augmentation | 5 % | Telephony codecs, RIRs, noise applied | Augmentation effect measured via A/B |
| EER / min-tDCF metrics | 10 % | Baseline numbers reproduced on ASVspoof eval | Application-specific cost model documented |
| Threshold calibration | 10 % | Threshold chosen via min-tDCF, not ad hoc | Threshold refresh cadence defined |
| Tandem integration with ASV | 10 % | CM runs before ASV; both scores logged | Policy dynamically requires second factor when CM < confidence |
| C2PA manifest completeness | 10 % | Manifest contains `trainedAlgorithmicMedia` + model + voice + timestamp + hash | Custom assertions for deployment ID; signer cert in trust list |
| Signing and verification | 10 % | Sign + verify work end-to-end | Signing cert rotation playbook; audit every verification failure |
| Watermark deployment | 10 % | Watermark embedded in TTS before delivery | Payload bound to manifest hash; survives µ-law + Opus cascade |
| Imperceptibility | 5 % | Listening test performed; audible artefacts absent | BS.1116 grading with trained listeners |
| Model card | 5 % | CM and TTS model cards published, kept current | Signed off by governance owner; refresh ≤ quarterly |
| Compliance alignment | 5 % | References EU AI Act Art. 50(2), FCC 24-17, NIST AI 600-1 | Explicitly binds pipeline to each obligation |

Fail = any 0-weight metric missing OR total < 70 %.

## 5. Common mistakes

- **Training CM only on ASVspoof corpora.** ASVspoof attacks go stale fast. A CM that is state-of-the-art on ASVspoof 2019 LA may be beaten by any 2024 commercial voice-clone service. Augment with current deepfake tools.
- **No deployment-condition augmentation.** Models trained on 16 kHz studio-quality audio collapse on 8 kHz µ-law telephony. Add the real codec cascade as augmentation.
- **Running ASV before CM.** ASV on a cloned sample often "passes." CM is the defender. Order matters.
- **EER-only reporting.** EER is a single scalar that hides the asymmetric cost of errors. Report min-tDCF as well.
- **Fixed threshold for life.** Deepfake quality moves quarterly. Threshold without a refresh cadence silently drifts into unsafe territory.
- **Trusting a CM that was never evaluated on your actual attack distribution.** Internal eval sets are not optional.
- **Treating voice-only auth as adequate with "any" CM.** CMs reduce risk; they do not eliminate it. High-value actions require a second factor regardless.
- **Attaching C2PA manifests to only file-shaped deliveries.** Streaming paths strip metadata. Add an in-band watermark.
- **Putting the watermark payload in plaintext.** A watermark payload that includes PII (caller name, account number) leaks when extracted. Payload must be a provenance ID that *indexes* into a database, not direct data.
- **Watermark key reuse across millions of samples.** A perceptual watermark system with a fixed key for all synthesis gives an attacker a very large corpus to reverse the watermark. Rotate the key material at the deployment granularity you can tolerate; log the active key per utterance.
- **Signing with an unlisted cert.** A verifier only trusts manifests from certs that chain to its trust list. Publish the signing cert to the C2PA trust registry or document a private trust policy for closed ecosystems.
- **Not caching manifest + audio-hash per utterance.** A manifest + audio pair without storage is a one-shot guarantee. Store the manifest keyed by hash so later verification is possible even after the file has been re-encoded.
- **Skipping the imperceptibility test.** A watermark that is audibly perceptible will be removed by the first user to notice it. ITU-R BS.1116-style testing is cheap and catches this.
- **Assuming C2PA replaces the EU AI Act Art. 50(4) disclosure.** It doesn't. The deployer still owes the human-readable disclosure on top of the machine-readable marker.
- **Burying model-card updates in a side repo.** NIST AI 600-1's MEASURE function points to living model cards; a model card that is nine months out of date is a governance failure.

## 6. References

Primary — ASVspoof series:

- ASVspoof 2019 database and challenge — https://www.asvspoof.org/index2019.html
- ASVspoof 2021 database and challenge — https://www.asvspoof.org/index2021.html
- ASVspoof 5 (2024) — https://www.asvspoof.org/
- Kinnunen et al., "t-DCF: a Detection Cost Function for the Tandem Assessment of Spoofing Countermeasures and Automatic Speaker Verification" (Odyssey 2018) — https://arxiv.org/abs/1804.09618
- Todisco et al., "ASVspoof 2019: Future Horizons in Spoofed and Fake Audio Detection" (Interspeech 2019) — https://arxiv.org/abs/1904.05441

Primary — CM architectures:

- Jung et al., "AASIST: Audio Anti-Spoofing Using Integrated Spectro-Temporal Graph Attention Networks" (ICASSP 2022) — https://arxiv.org/abs/2110.01200
- Tak et al., "End-to-end anti-spoofing with RawNet2" (ICASSP 2021) — https://arxiv.org/abs/2011.01108

Primary — C2PA and provenance:

- C2PA Technical Specification — https://c2pa.org/specifications/
- C2PA Overview — https://c2pa.org/
- `c2pa-rs` reference implementation — https://github.com/contentauth/c2pa-rs
- IPTC NewsCodes Digital Source Type — http://cv.iptc.org/newscodes/digitalsourcetype/

Primary — audio watermarking:

- Meta AudioSeal — San Roman et al., "Proactive Detection of Voice Cloning with Localized Watermarking" (ICML 2024), MIT License — https://github.com/facebookresearch/audioseal — paper: https://arxiv.org/abs/2401.17264
- WavMark — Chen et al., "WavMark: Watermarking for Audio Generation" (2023), MIT License — https://github.com/wavmark/wavmark — paper: https://arxiv.org/abs/2308.12770
- ITU-R BS.1116 — Methods for the subjective assessment of small impairments in audio systems — https://www.itu.int/rec/R-REC-BS.1116/en

Primary — compliance alignment:

- EU AI Act Article 50 — https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=OJ:L_202401689
- FCC 2024 Declaratory Ruling on AI-generated voices (FCC 24-17) — https://www.fcc.gov/document/fcc-makes-ai-generated-voices-robocalls-illegal

Standards, governance, and practitioner references:

- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1: Generative AI Profile — https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- VeriSwarm Trust Center — https://veriswarm.ai/trust (example of a voice-AI vendor publishing anti-spoofing posture and content-provenance commitments)

Source policy note. The ASVspoof challenge rotates datasets and metrics with each edition; the C2PA specification is on a fast release train; audio-watermark research has produced new methods on roughly a quarterly cadence since 2023. Every numeric claim in this solution (EERs, payload-recovery rates, cost-model parameters) should be re-measured on your own corpus and re-checked against the latest published baselines before shipping.
