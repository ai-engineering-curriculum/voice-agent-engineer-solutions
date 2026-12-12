# exercise-03 — EU AI Act Article 5 and 50 Mapping for Voice Agents — Reference Solution

## 1. Solution overview

The EU Artificial Intelligence Act (Regulation (EU) 2024/1689) is the first horizontal AI statute in a major jurisdiction. For voice-agent engineers, two of its articles do most of the work:

- **Article 5 — Prohibited AI practices.** A short list of use cases the Union forbids outright, with the heaviest penalties in the Act. Several of them map directly to voice-agent capabilities (subliminal/manipulative techniques, exploitation of vulnerabilities, emotion inference in workplace/education, biometric categorisation of sensitive attributes, real-time remote biometric identification by law enforcement in public spaces). Prohibitions in Article 5 took effect on **2 February 2025**.
- **Article 50 — Transparency obligations for providers and deployers of certain AI systems.** Imposes disclosure duties on systems that interact with natural persons (incl. voice agents), on emotion-recognition and biometric-categorisation systems, and on generative AI that produces audio/video that could be mistaken for authentic. Article 50 applies from **2 August 2026**.

This solution maps voice-agent features to specific Article 5 prohibitions and Article 50 obligations, works through a design decision tree for each feature, and produces the per-call disclosures and compliance artifacts a deployer needs to ship into the EU. Rubric, validation, and common mistakes follow.

Two orientation points:

- **The Act's scope is extraterritorial.** Article 2 reaches any provider that places an AI system on the EU market or puts it into service in the EU, and any deployer established in the EU — plus any provider or deployer "where the output produced by the AI system is used in the Union." A voice agent hosted in the US that answers calls from EU callers is in scope.
- **The Act stacks on top of GDPR.** Article 5 prohibitions and Article 50 disclosures do not replace GDPR lawful-basis analysis, data-minimisation, or data-subject rights. Treat GDPR compliance as the GDPR exercise (not this one) and Article 5/50 as an *additional* overlay.

<!-- verify-at-runtime: the Act is at Level 1 implementation; secondary legislation (delegated acts, Commission guidelines, harmonised standards) is still being written. Re-pull against the AI Office's published guidance before shipping. -->

## 2. Implementation

### 2.1 Article 5 — the prohibitions that touch voice agents

Article 5(1) lists prohibited practices. Lettering follows the published Regulation (OJ L, 12.7.2024) with the final numbering adopted at the trilogue closing.

| Clause | Prohibition (paraphrased; verify text) | Voice-agent trigger |
|---|---|---|
| 5(1)(a) | AI that uses **subliminal, purposefully manipulative, or deceptive techniques** beyond a person's consciousness or awareness, with the objective or effect of **materially distorting behaviour** and causing (or reasonably likely to cause) significant harm | A voice agent whose prompt or model is tuned to emotional manipulation (fear, urgency, false intimacy) to push transactions the caller wouldn't otherwise make |
| 5(1)(b) | AI that **exploits vulnerabilities** of a natural person or group due to age, disability, or a specific social/economic situation, with the same materially-distorting-behaviour-and-harm test | A voice agent that detects signs of cognitive impairment or financial distress and uses that signal to accelerate a transaction; or a child-directed assistant that uses developmental vulnerabilities |
| 5(1)(c) | **Social scoring** by public authorities or on their behalf when the score causes detrimental or disproportionate treatment in contexts unrelated to data origin | Rare for commercial voice agents, but relevant if a voice-agent "trust score" is sold to a public body for benefit allocation |
| 5(1)(d) | **Predictive policing** solely on profiling or personality-trait assessment | Not typical for consumer voice agents; relevant if the agent feeds a law-enforcement profile |
| 5(1)(e) | **Untargeted scraping** of facial images from internet/CCTV to build a facial-recognition database | The voice analogue would be mass scraping of voice samples; relevant to speaker-ID training pipelines |
| 5(1)(f) | **Emotion inference** in the areas of **workplace and education institutions**, except where justified for medical or safety reasons | A voice agent used for employee coaching or call-center "emotion scoring" of agents or callers in a workplace context; or an edtech voice tutor that infers student emotion |
| 5(1)(g) | **Biometric categorisation** that infers **race, political opinions, trade-union membership, religious or philosophical beliefs, sex life, or sexual orientation** (very narrow forensic exceptions aside) | Any voice-agent feature that classifies callers along these sensitive dimensions from their voice (e.g., "likely conservative-voter" demographic inference) |
| 5(1)(h) | **Real-time remote biometric identification in publicly accessible spaces by law enforcement**, subject to narrow exceptions | Not typical for commercial deployments; relevant if the voice agent is used by law enforcement for real-time identification |

The deeply voice-relevant prohibitions are **(a) manipulative/deceptive techniques, (b) exploitation of vulnerability, (f) workplace/education emotion inference, and (g) sensitive biometric categorisation**. The rest is largely out-of-scope for a commercial voice agent and in-scope only for very specific operator classes.

### 2.2 Article 5 feature-by-feature map

The mapping below is a design artifact. For each voice-agent feature the engineer answers (1) is any Article 5 clause triggered, (2) if so, is the feature scoped to a non-prohibited use, (3) what compensating controls prove the feature is not within the prohibition.

| Feature | Article 5 clause(s) | Prohibited by default? | Allowed shape | Controls to document |
|---|---|---|---|---|
| High-urgency sales scripts ("only three left — act now") | 5(1)(a) | **Only if** the urgency is false *and* caller behaviour is materially distorted and harmed | Factual, verifiable urgency + no coercion of vulnerable callers | Script version control, truth-of-claim audit, outcome fairness tests |
| "Caller intent" classifier that infers purchase intent | — | Not prohibited (Art. 5 doesn't reach generic intent) | — | Document scope of inference (no sensitive categories) |
| Caller sentiment / emotion detector, **enterprise call-center** context | 5(1)(f) | **Yes** — "emotion in workplace" prohibition | Switch to allowed categories ("agitated → route to escalation" uses stress *signal*, not inferred emotion; or restrict to safety-only use) | Legal justification for medical/safety carve-out, deployment DPIA |
| Caller sentiment detector, **retail support** context (consumer) | — | Not under 5(1)(f) — workplace context is required | — | Still Article 50(3) disclosure if used; still a GDPR DPIA |
| Edtech voice tutor that infers student frustration | 5(1)(f) | **Yes** — education institution context | Remove emotion inference; route on *explicit* signals (keyword, hesitation length) | Removed-feature evidence, pedagogy design |
| Voice-based "cognitive decline" screener (medical device) | 5(1)(b), (f) with medical carve-out | Not prohibited if positioned as a medical device under MDR and 5(1)(f)'s medical/safety exception | Must be a medical device; subject to MDR 2017/745 | MDR conformity assessment, intended-use documentation |
| Agent that detects caller's political affiliation from accent/word choice | 5(1)(g) | **Yes** — sensitive category inference | Remove feature; replace with explicit opt-in self-identification | Deletion ADR, model-card update |
| Voice clone of a public figure for entertainment | Possibly 5(1)(a) if deceptive; otherwise Article 50(4) | Not prohibited per se | Watermark + clear disclosure under 50(4); do not impersonate without authorisation (IP law separate) | Provenance manifest (see exercise-05), consent from the voice holder |
| Caller "financial vulnerability" classifier that unlocks aggressive upsell | 5(1)(b) | **Yes** — exploitation of economic vulnerability | Don't use the classifier to accelerate purchase; use it to de-risk (e.g., route to hardship team) | Policy document, routing audit |
| Real-time remote voice-ID in a public plaza by police | 5(1)(h) | **Yes**, subject to narrow Article 5(2)-(4) exceptions | Only under the Act's exemptions with judicial authorisation | Out-of-scope for commercial deployments |

**Penalties for Article 5 violations** (Article 99(3)): administrative fines of up to **€35 million or 7 % of worldwide annual turnover**, whichever is higher. This is the highest fine tier in the Act.

### 2.3 Article 50 — transparency obligations for voice agents

Article 50 creates four disclosure obligations relevant to voice agents.

| Clause | Obligation | Who bears it | Voice-agent trigger |
|---|---|---|---|
| 50(1) | Providers of AI systems **intended to interact directly with natural persons** must design them so that natural persons are **informed that they are interacting with an AI**, unless obvious from the circumstances or specifically authorised by law | Provider | Any conversational voice agent (TTS reply, voice bot) |
| 50(2) | Providers of AI systems generating **synthetic audio, image, video, or text** must ensure outputs are **marked in a machine-readable format** as artificially generated or manipulated | Provider | TTS output, voice cloning, any synthesized audio |
| 50(3) | Deployers of **emotion-recognition** or **biometric-categorisation** systems must **inform natural persons exposed** and process data lawfully under GDPR | Deployer | Any voice-agent deployment that uses emotion or biometric categorisation outputs (still subject to Article 5(1)(f)/(g) carve-outs) |
| 50(4) | Deployers of AI systems generating or manipulating **deep-fake** content must **disclose** that the content is artificially generated or manipulated; artistic/creative/satirical carve-outs apply | Deployer | Voice-clone used to produce content that could pass as a real person's audio |

Article 50(1) is the headline obligation for voice agents: **every EU-reachable voice agent must identify itself as an AI** at the start of the interaction, unless the fact is already obvious.

**Penalties for Article 50 violations** (Article 99(4)): up to **€15 million or 3 % of worldwide annual turnover**, whichever is higher.

### 2.4 Worked example — Article 50(1) opener

```
[Call connects. The voice agent has 2 seconds to make the required disclosure.]

Agent (TTS):
  "Hi, this is Jordan — an automated assistant from Acme Lending. I'm an AI;
   I don't record my own experiences, but this call may be recorded. You can
   say 'human' at any point and I'll transfer you to a person. How can I help?"
```

Why this meets Article 50(1):

- "an automated assistant" + "I'm an AI" — informs the caller unambiguously that they are interacting with an AI. The disclosure is delivered **in the first turn**, before the caller shares information.
- "You can say 'human' at any point" — gives an explicit path out of the AI interaction, which aligns with the "deployer considerations" the AI Office has signaled on meaningful choice. (The Act itself does not strictly require a human handoff path, but it is a strong compliance posture.)
- "this call may be recorded" — satisfies GDPR Article 13 fairness and any relevant state recording laws (see exercise-02). Not required by Article 50, but overlaps.

If the circumstances make the AI nature **obvious** (e.g., a phone tree that explicitly says "you've reached our AI assistant" before the agent speaks), Article 50(1) permits the omission — but a defensive design assumes the obviousness exception does not apply.

### 2.5 Article 50(2) — machine-readable marking of synthetic audio

Article 50(2) requires outputs of generative AI that produce synthetic audio to be **marked in a machine-readable format** as artificially generated or manipulated. The Act permits the Commission to encourage standards (Article 50(7)); the *de facto* standard emerging is **C2PA (Content Provenance and Authenticity)**.

Voice-agent engineering implication: **every TTS clip the agent plays must carry a C2PA manifest** (or equivalent machine-readable marker) as it leaves the TTS provider. For telephony streams (µ-law, Opus), where in-band watermarking is the only option, audio watermarks (e.g., Audible Magic-style or research-grade perceptual watermarks) are the practical delivery vehicle. See exercise-05 for the implementation.

A working marking policy looks like:

- Each TTS synthesis call attaches a C2PA manifest to the audio bytes before they leave the TTS process.
- The manifest records: the model identifier, the voice identifier, the generation timestamp, and the deployment id. It is signed with the provider's private key.
- A perceptual audio watermark is additionally embedded inline for formats that will be transcoded to lossy telephony codecs (so the watermark survives transcoding).
- The TTS output cache retains the manifest-attached version; a stripped version is never shipped.

### 2.6 Article 50(3) — emotion recognition disclosure

If the deployment uses emotion recognition at all — even in allowed contexts (e.g., consumer retail support after an Article 5(1)(f) analysis) — the deployer must inform exposed natural persons. A practical disclosure:

```
Agent:
  "By the way, Acme uses tone and pacing cues on this call to decide when to
   bring in a human representative. We don't infer medical or personal attributes
   from how you sound. You can say 'opt out of voice analysis' and we'll switch
   to text-only handling for the rest of the call."
```

Three design notes:

- The disclosure is **concrete**: it names what signals are used and what decision they influence.
- It offers an **opt-out**. Article 50(3) requires informing; GDPR lawful-basis still applies and an opt-out is often the simplest way to deliver Article 6/9 compliance.
- The data must be processed under a GDPR lawful basis, and if it includes special-category data (ethnic origin, health, religion, etc.) under Article 9, one of the Article 9(2) conditions must apply (usually explicit consent).

### 2.7 Article 50(4) — deep-fake disclosure

A voice agent that plays back a cloned voice of a specific person (e.g., a celebrity greeting, a recreated voice of a deceased family member in a memorial product) is producing a deep-fake under Article 50(4) if the output "appreciably resembles existing persons" and could be mistaken for authentic. The deployer must disclose that the content is artificially generated.

Allowed shape:

- **Clear disclosure** before the cloned-voice content plays: "The following message uses a synthesized voice. It is not a recording of the real person."
- **Written consent from the voice holder** (not an Article 50 obligation; separate publicity-rights law) wherever the cloned voice is of an identifiable living person.
- **Watermarking** per Article 50(2).

Article 50(4)'s *artistic/creative/satirical carve-outs* allow lighter disclosure (e.g., in-credits rather than pre-roll), but nothing in the carve-outs waives Article 5(1)(a) if the deep-fake is also deceptive and harmful.

### 2.8 Decision tree — shipping a voice-agent feature into the EU

```
Is the feature an AI system or component within the meaning of Article 3?
├── No → out of scope for the Act (but GDPR likely still applies).
└── Yes
    ├── Does the feature trigger any Article 5 prohibition?
    │   ├── Yes → STOP. Either (a) redesign out of the prohibited scope, or
    │   │        (b) rely on a specific Article 5 exception and document it
    │   │        with legal sign-off.
    │   └── No → continue.
    ├── Is the feature a "high-risk AI system" under Article 6 and Annex III?
    │   ├── Yes → full Chapter III conformity assessment required (out of scope
    │   │        for this exercise; see the Act, Articles 8–27).
    │   └── No → continue.
    ├── Is the feature a "general-purpose AI model" per Article 51?
    │   ├── Yes → Chapter V obligations (model cards, documentation, systemic
    │   │        risk testing if above threshold). Out of scope for this exercise.
    │   └── No → continue.
    └── Article 50 analysis:
        ├── Does the system interact directly with natural persons?      [50(1)]
        ├── Does the system generate synthetic audio/image/video/text?   [50(2)]
        ├── Is the system an emotion-recognition or
        │   biometric-categorisation system?                              [50(3)]
        └── Does the system generate or manipulate deep-fake content?    [50(4)]

        For every "yes": implement the corresponding disclosure + record it in
        the deployer's register of AI systems (Article 72 post-market monitoring).
```

### 2.9 Compliance artifacts to produce

- **AI System Register.** A per-system record naming the Article 50 obligations that apply, the disclosure text used, and the person signing off. Article 72 of the Act expects a post-market monitoring system; the register is its ledger.
- **Deployer-side DPIA / Fundamental Rights Impact Assessment (FRIA).** Article 27 requires a FRIA for high-risk systems deployed by certain public and private actors. Even for non-high-risk voice agents, a DPIA under GDPR Article 35 is often appropriate; piggyback the Article 5/50 analysis on it to avoid duplicate reviews.
- **Disclosure text versioning.** Every Article 50 disclosure is versioned. Changes are reviewed before deployment; a hash of the exact played text is stored in the call record.
- **Prohibited-practice audit.** A quarterly review that walks each product feature against Article 5(1)(a)–(h) and records the no-prohibition finding with evidence.
- **Marking / watermarking proof.** For Article 50(2), a sample TTS output is pulled weekly and the manifest is verified end-to-end.

### 2.10 Decision rationale

**Why Article 5 is a product-design axis, not a deployment axis.** Article 5 prohibits certain *systems*, not just certain uses. If the system is capable of a prohibited practice, redesigning the deployment is not sufficient; the capability itself must be removed or contained. For an engineer, this means Article 5 analysis belongs in design review, not in go-live review.

**Why the Article 50(1) disclosure is one sentence in the opener.** The Act requires informing the natural person "at the latest at the time of the first interaction." A two-second opener ("I'm an AI") is the shortest compliant shape. Burying the disclosure in a FAQ or in the "about" page of a website does not meet the requirement.

**Why marking under Article 50(2) uses C2PA + inline watermark, not just C2PA.** C2PA manifests are side-car metadata; telephony transcoding strips metadata. For a voice agent that terminates calls over the PSTN, only an in-band watermark survives. The two mechanisms are complementary: C2PA for file-based delivery, watermark for streaming/telephony. See exercise-05.

**Why emotion recognition is treated as presumed-prohibited in workplace/education contexts.** Article 5(1)(f) is unambiguous on this point. Even a seemingly benign "sentiment analytics" feature over a call-center workforce is a workplace emotion-recognition system, and only the medical/safety carve-out can save it. Design rules should default to disabled in these contexts and require explicit legal sign-off to enable.

**Why Article 50 disclosures are stored, not just rendered.** Enforcement under Article 99 is per-violation. A deployer that cannot reproduce the exact disclosure a given caller heard on a given date loses the enforcement argument. Store the text + hash per call.

## 3. Validation steps

1. **Feature map review.** Walk every voice-agent feature against the Article 5 column of the matrix (§ 2.2). Each feature has an explicit "triggered/not triggered" finding with a one-paragraph rationale. Features that trigger a prohibition carry either (a) a design change ticket or (b) a documented exception with legal sign-off.
2. **Article 50(1) opener audit.** Record a sample call from an EU-region phone number. Transcribe the first 15 seconds. Verify the "I'm an AI" disclosure appears in the first agent turn. If `welcomeGreeting` or TwiML `<Say>` prepends the agent, the pre-roll is included in the audit.
3. **Article 50(2) marking end-to-end.** Capture a TTS clip as it leaves the provider. Verify (a) a C2PA manifest is attached; (b) the manifest validates against the provider's signing cert; (c) an audio watermark is present and recoverable after a µ-law transcode round-trip (see exercise-05 for the test harness).
4. **Article 50(3) emotion-recognition drill.** If the deployment uses sentiment/tone features, call from an EU number. Confirm the disclosure (§ 2.6) is spoken. Opt out mid-call ("opt out of voice analysis"). Confirm the pipeline ceases emotion/tone inference within the call and marks the consent record.
5. **Article 50(4) deep-fake drill.** If a cloned voice is used, confirm the pre-roll disclosure is present and the output carries the Article 50(2) marking.
6. **AI System Register check.** For each voice-agent feature, confirm an entry in the register exists, dated within the last quarter, and names the Article 50 obligations that apply.
7. **FRIA / DPIA completeness.** If the deployer is a public body or a qualifying private entity under Article 27, confirm the FRIA is on file and within its review window.
8. **Post-market monitoring (Article 72).** Confirm a mechanism exists to collect feedback on incidents and malfunctions and that the mechanism is wired to the AI System Register.
9. **Scope boundary test.** Call the voice agent from a non-EU number. Confirm the Article 50 disclosures are *still* spoken if the output is used in the Union (e.g., a US-origin enterprise caller consuming the output in Germany). The simpler alternative is "Article 50 disclosures on all calls everywhere"; most deployers take this path to avoid scoping errors.
10. **Legal review.** Have an EU-data-protection or AI-regulation attorney review the Article 5 matrix and the disclosure set once before launch and again after any Commission guidance update.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Article 5 clause coverage | 15 % | Candidate names all voice-relevant clauses ((a), (b), (f), (g)) and analyses each | All of (a)–(h) analysed; penalties quoted; extraterritoriality noted |
| Article 5 per-feature map | 15 % | Every product feature has an Article 5 finding | Feature map is versioned, reviewed quarterly, linked from the AI System Register |
| Article 50(1) disclosure | 10 % | Opener includes an "I'm an AI" line at the start of the first turn | Opener is dynamic per locale; stored with hash per call |
| Article 50(2) marking | 15 % | TTS outputs carry a machine-readable marker | C2PA manifest + inline watermark for telephony; verified end-to-end |
| Article 50(3) emotion disclosure | 10 % | Disclosure is explicit, names signals, offers opt-out | Opt-out propagates to the pipeline within the same turn |
| Article 50(4) deep-fake disclosure | 5 % | Pre-roll disclosure present for cloned-voice content | Artistic carve-out documented if invoked; voice-holder consent captured |
| Register / FRIA / DPIA | 10 % | AI System Register entries exist for all features | FRIA for applicable deployments; register linked to GDPR DPIA |
| Prohibited-practice audit | 10 % | Quarterly audit on record | Walk-through notes signed by legal |
| Extraterritorial scope handling | 5 % | Candidate explains Article 2 scope and chooses a consistent scope strategy | Scope decision documented and backed by caller-geo routing |
| GDPR coordination | 5 % | Candidate explains that Act stacks on GDPR, not replaces it | DPIA references the Article 5/50 findings |

Fail = Article 5(1)(f)/(g) missing OR Article 50(1) missing OR total < 70 %.

## 5. Common mistakes

- **Treating Article 50 as the whole analysis.** Article 50 is transparency; Article 5 is prohibition. A product that satisfies Article 50 but triggers Article 5 is still illegal. Always run Article 5 first.
- **"We don't deploy in the EU" with no evidence.** Article 2's extraterritorial reach follows the *output*. A US SaaS whose voice agent is accessed by EU end-users is in scope. Produce a geo-routing design that either excludes EU callers or applies the Act.
- **Emotion recognition behind a feature flag with no Article 5 analysis.** In a workplace/education deployment, the feature is prohibited regardless of flag state. The capability must be scoped out, not toggled off.
- **Biometric categorisation hiding in "demographic inference."** Features that infer gender, age range, or ethnicity from voice are biometric categorisation. If they touch any of the Article 5(1)(g) categories, they are prohibited; if not, they are still Article 50(3) disclosure-triggers.
- **Treating "obviousness" as the default escape from Article 50(1).** The "unless obvious from the circumstances" clause is narrow and jurisdiction-dependent. Default to explicit disclosure; invoke obviousness only with legal sign-off.
- **Attaching C2PA manifests only to downloaded files.** Telephony strips metadata. For live calls, the Article 50(2) marker must be in-band (perceptual watermark). See exercise-05.
- **Static disclosure text.** Disclosure requirements evolve with Commission guidance (Article 96 Commission guidelines are developing). Hard-coding one disclosure version and leaving it unchanged for 18 months is a stale-governance failure.
- **Confusing emotion recognition with emotion inference.** Article 3 defines "emotion recognition system" as one that identifies or infers emotions or intentions "on the basis of biometric data." A model that reads text-only transcripts for sentiment is arguably outside this definition; a model that reads tone/pitch is inside it. Err toward inside.
- **Assuming the "artistic/creative" carve-out in 50(4) waives 50(2).** It doesn't. The output still has to be marked as artificially generated.
- **Ignoring the General-Purpose AI (GPAI) obligations.** A voice agent that integrates an underlying GPAI model (e.g., GPT-4o-audio) inherits visibility into the GPAI provider's model-card and transparency documentation. Chapter V obligations (Articles 51-55) apply to the model provider, but the deployer should still demand the artifacts.
- **No change management when the Act's secondary legislation updates.** The AI Office is publishing guidelines on a rolling basis. A compliance program without a mechanism to watch and respond to new guidance will drift.

## 6. References

Primary — EU statute and implementing guidance:

- Regulation (EU) 2024/1689 — Artificial Intelligence Act — https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=OJ:L_202401689
- Article 5 (prohibited practices) — within the Regulation
- Article 50 (transparency) — within the Regulation
- Article 99 (penalties) — within the Regulation
- Article 2 (scope) — within the Regulation

- European Commission — Artificial Intelligence Act overview — https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai
- European Commission AI Office — https://digital-strategy.ec.europa.eu/en/policies/ai-office
- European Commission guidelines on prohibited AI practices (Article 5) — https://digital-strategy.ec.europa.eu/en/library/commission-guidelines-prohibited-artificial-intelligence-ai-practices-established-regulation-eu <!-- needs-research: confirm final URL / adoption date -->
- European Commission guidelines on AI system definition (Article 3) — https://digital-strategy.ec.europa.eu/en/library/commission-guidelines-definition-artificial-intelligence-system-established-regulation-eu <!-- needs-research: confirm final URL -->

Primary — related EU instruments:

- Regulation (EU) 2016/679 — General Data Protection Regulation (GDPR) — https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Regulation (EU) 2017/745 — Medical Devices Regulation (MDR) — https://eur-lex.europa.eu/eli/reg/2017/745/oj

Standards, governance, and practitioner references:

- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1: Generative AI Profile — https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- C2PA technical specification — https://c2pa.org/specifications/ (for the Article 50(2) marking implementation; see exercise-05)
- VeriSwarm Trust Center — https://veriswarm.ai/trust (example of a vendor publishing Article 50 disclosures and AI System Register entries)

Source policy note. Article 5 took effect 2 February 2025; Article 50 applies from 2 August 2026; the GPAI and high-risk obligations phase in through 2027. Every date, numbered clause, and penalty figure in this solution should be re-verified against the published OJ text and the AI Office's guidance before shipping.
