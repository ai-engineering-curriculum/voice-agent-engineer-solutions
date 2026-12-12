# exercise-02 — State Consent-Law Matrix and the Illinois BIPA Voiceprint Case — Reference Solution

## 1. Solution overview

The federal TCPA (exercise-01) is the floor. Many US states layer their own statutes on top: stricter dialing-time windows, broader private rights of action, call-recording rules that require all-party consent, and — most consequentially for voice agents — **biometric-identifier statutes** that treat a *voiceprint* as regulated biological data. A voice-agent engineer who ships nationally must produce a reasoned **state consent-law matrix** showing which rules fire where, and a **playbook for Illinois**, which is the single highest-risk jurisdiction thanks to the Biometric Information Privacy Act (BIPA, 740 ILCS 14).

This solution:

- Builds a state matrix across three independent legal axes (telemarketing/TCPA analogue, call-recording consent, biometric-identifier statute).
- Works through the Illinois BIPA fact pattern end-to-end: what counts as a "voiceprint," when § 14/15 obligations attach, the private right of action, and the 2023 *Cothron* ruling on per-scan accrual.
- Gives a dial-time engineering decision tree that treats each axis as an independent gate.
- Provides rubric, validation steps, and common mistakes.

The point is **not** to memorize fifty state statutes. It is to understand the *axes* (telemarketing, recording, biometrics) that compose a jurisdiction's rule set, and then look up the specific values per state at ship time. Statutes change; the axes are stable.

<!-- verify-at-runtime: state statutes and case law change constantly. Every citation here is as of 2026 and must be re-pulled from the applicable state code / case reporter before shipping. -->

## 2. Implementation

### 2.1 The three axes of state voice-agent compliance

A single outbound voice-agent call can trigger three independent statutory regimes in the called party's state:

1. **Telemarketing consent and time-of-day analogues.** Most states have a "mini-TCPA" that mirrors federal rules with state-specific overlays: narrower calling windows, stricter DNC registries, broader definitions of "automated dialer," and in some cases a **private right of action** with statutory damages (Florida FTSA, Oklahoma TCPA, Washington CEMA).
2. **Call-recording / eavesdropping consent.** Federal law and most states are **one-party consent**: a party to the call may record. **Two-party / all-party-consent states** (California, Connecticut, Delaware, Florida, Illinois, Maryland, Massachusetts, Montana, Nevada, New Hampshire, Pennsylvania, Washington — list varies by authority) require every party to consent. Voice agents *always* record (the STT pipeline retains audio, the LLM logs transcripts); treat every call as recorded for the purpose of this axis.
3. **Biometric-identifier statutes.** A handful of states regulate the collection and use of biometric data, including **voiceprints**. Illinois (BIPA, 740 ILCS 14), Texas (CUBI, Tex. Bus. & Com. Code § 503.001), and Washington (RCW 19.375) are the most prominent. California covers biometric data via CCPA/CPRA (Cal. Civ. Code § 1798.140) and SB 1121, with specific requirements for "sensitive personal information."

A compliant national deployment must check **all three axes per state**. A state matrix is the artifact that encodes this.

### 2.2 Worked state matrix

The matrix below is a worked example for a representative sample of states. Treat it as a *schema* — any production deployment maintains its own version with state-specific counsel review and a change date.

| State | Telemarketing analogue | Private right of action? | Call hours (telemarketing to residential) | Recording consent | Biometric statute (covers voiceprint?) | Notes |
|---|---|---|---|---|---|---|
| Alabama | None dedicated; follows TCPA | No | 8 a.m. – 8 p.m. local | One-party | None | Follows federal floor. |
| California | CCPA/CPRA (data), Business & Professions Code § 17591 (robo) | Yes (CCPA/CPRA private action for data breach only) | 8 a.m. – 9 p.m. local | **All-party** (Cal. Penal Code § 632) | CCPA/CPRA treats biometric data (incl. voiceprint) as "sensitive personal information"; no private action for processing | Record only after explicit consent on the call; "This call is being recorded" at the start. |
| Connecticut | CGS § 42-288a | Yes | 9 a.m. – 9 p.m. | **All-party** (CGS § 52-570d) | None statewide | Narrower calling window than federal. |
| Florida | FTSA (Fla. Stat. § 501.059) | **Yes** — statutory damages $500–$1,500/call | 8 a.m. – 8 p.m. local | **All-party** (Fla. Stat. § 934.03) | None statewide | FTSA amended in 2023 to add a 30-day pre-suit notice; still high-risk. |
| Illinois | Automatic Telephone Dialers Act (815 ILCS 305) | No (state-level) | 8 a.m. – 9 p.m. | **All-party** (720 ILCS 5/14-2) | **BIPA — yes, voiceprint explicitly** (740 ILCS 14/10) | Highest-risk state for voice agents. See §2.3. |
| Indiana | Indiana Telephone Privacy Act (Ind. Code § 24-4.7) | Yes | 8 a.m. – 9 p.m. | One-party | None | Private right of action for TCPA-analogue violations. |
| Maryland | Md. Com. Law § 14-3301 | No | 8 a.m. – 9 p.m. | **All-party** (Md. Cts. & Jud. Proc. § 10-402) | None | Recording a call without all-party consent is a felony. |
| Massachusetts | 940 CMR 3.00 (regulations under Chap. 93A) | Yes (Chap. 93A unfair practices) | 8 a.m. – 8 p.m. | **All-party** (G.L. c. 272, § 99) | None statewide | Treble damages available for knowing/willful 93A violation. |
| New York | GBL § 399-p (ADAD / recorded message) | No | 8 a.m. – 9 p.m. | One-party | NYC Admin. Code § 22-1201 (NYC only, commercial use of biometric id.) | NYC ordinance applies only inside the five boroughs. |
| Oklahoma | Okla. Telephone Solicitation Act (15 O.S. § 775C.1) | **Yes** — $500–$1,500/call, similar structure to Florida | 8 a.m. – 8 p.m. | One-party | None | Enacted 2022; plaintiffs' bar active. |
| Pennsylvania | Telemarketer Registration Act (73 P.S. § 2241) | Yes | 8 a.m. – 9 p.m. | **All-party** (18 Pa.C.S. § 5704) | None statewide | Wiretap act applies even to calls where one party is in another state. |
| Texas | Texas Business & Commerce Code § 302.251 | No (private action limited) | 9 a.m. – 9 p.m. | One-party | **CUBI** (Tex. Bus. & Com. Code § 503.001) — voiceprint covered; enforced by the Attorney General only (no private action) | Lower risk than BIPA but AG enforcement is active. |
| Washington | CEMA (RCW 19.190) | Yes | 8 a.m. – 9 p.m. | **All-party** (RCW 9.73.030) | **My Health My Data Act** (RCW 19.373, biometric health data); separate biometric collection statute (RCW 19.375) — voiceprint covered when used for commercial purposes | 2023 MHMDA expanded biometric-health scope; has private right of action. |

<!-- needs-research: refresh the full 50-state matrix from current state codes at ship time; the sample above intentionally stops short of being comprehensive. -->

Three things to internalize before using this table:

- **"Private right of action" is the risk-weight knob.** States with a private right of action with per-call statutory damages (FL FTSA, OK TSA, WA CEMA, IL BIPA) are the ones that drive class-action volume. Everything else is primarily AG- or FCC-enforced.
- **Recording consent is a dial-time check, not a UX decision.** If the destination state is all-party, the opening disclosure must include "this call is being recorded" **before** any audio is captured for transcription. Trim or delay STT buffer accordingly.
- **Biometric statutes are activated by *use*, not by *recording*.** Transcribing a call for STT does *not* create a voiceprint. Running the audio through a speaker-identification / speaker-verification model *does*. This distinction is where the Illinois BIPA fact pattern lives.

### 2.3 The Illinois BIPA voiceprint case — fact pattern

BIPA (740 ILCS 14) is the single highest-risk US biometric statute for voice agents. Three features make it uniquely consequential:

1. **"Voiceprint" is an enumerated biometric identifier.** 740 ILCS 14/10 defines "biometric identifier" to include retina/iris scan, fingerprint, hand scan, face geometry, **and voiceprint**. A voiceprint is any representation (vector, embedding, template) derived from a person's voice that can be used to identify them.
2. **Section 15 imposes four substantive duties on private entities.**
   - **§ 15(a)** — written retention/destruction policy, publicly available, with a schedule and guidelines for permanent destruction no later than the first of (a) satisfaction of the initial purpose or (b) three years after the last interaction.
   - **§ 15(b)** — informed written consent *before* collection. Must disclose the purpose, duration of storage, and use.
   - **§ 15(c)** — no sale, lease, trade, or profit from the biometric identifier.
   - **§ 15(d)** — limited disclosure.
3. **Private right of action under § 20 with statutory damages: $1,000 per negligent violation, $5,000 per intentional/reckless violation.** No actual harm required (*Rosenbach v. Six Flags*, 2019 IL 123186).

The 2023 Illinois Supreme Court ruling in ***Cothron v. White Castle*** (2023 IL 128004) held that a **separate claim accrues each time** a biometric identifier is collected or disclosed in violation of § 15(b) or § 15(d). For a voice agent that extracts a speaker embedding on every utterance, this is catastrophic — every embedding could be a separate violation. The Court recognized the compounding problem and left remedial flexibility ("courts presiding over class actions … may fashion a damages award"), and the Illinois Legislature amended BIPA in 2024 (SB 2979, Public Act 103-0769) to **cap collection-based accrual to a single violation per person for § 15(b) and (d)** when multiple collections are of the same type. This narrows but does not eliminate the exposure.

### 2.4 When does a voice agent "collect a voiceprint" under BIPA?

Any of the following, when applied to a caller located in Illinois, **does** collect a voiceprint:

- Running the captured audio through a speaker-identification or speaker-verification model (any model that outputs an embedding usable for identity decisions).
- Running the captured audio through a diarization model whose speaker-embedding output is persisted, even if the only immediate use is label disambiguation.
- Uploading a reference sample at account creation to enable future "voice login."
- Training or fine-tuning a speaker model on the recorded calls.

The following **does not**, in itself, create a voiceprint:

- Streaming STT (speech-to-text transcription) where the model consumes acoustics and emits text, and no speaker-identifying representation is retained.
- Voice activity detection (energy/model-based silence detection), which does not produce an identifier.
- Temporary caching of raw audio solely to perform transcription and then purging within the retention window.

The line is *persistence of an identity-mapping representation*. If what leaves the model is "speaker A said X" with no model that can later match A to a new call, that is text; it is not a voiceprint. If what leaves the model is "speaker embedding = [128-float vector] stored under caller_id", that is a voiceprint.

### 2.5 Compliant Illinois voiceprint flow

```
[Inbound call, caller geolocated to Illinois by phone-state lookup.]

Step 1 — Dial-time gate (if outbound): state_rules[IL] fires.
  - Honor IL ATDA calling window 8 a.m. – 9 p.m. local.
  - Record-consent: IL is all-party; include "this call is being recorded" in opener.

Step 2 — If the agent plans to enroll or recognize voice:
  BLOCK the biometric path until § 15(b) consent is captured.

Step 3 — Capture § 15(b) consent.
  (a) Agent plays or shows the written disclosure.
  (b) Disclosure includes: the specific purpose, specific duration, and specific use.
  (c) Caller affirmatively consents (DTMF press, voice "yes", or signed web flow).
  (d) Consent record stored.

Step 4 — Only after Step 3 succeeds, extract and persist the voiceprint.

Step 5 — Every embedding is tagged with:
  - caller_id, consent_record_id, purpose, extraction_timestamp,
  - destruction_due_at = min(initial_purpose_satisfied, extraction_timestamp + 3y).

Step 6 — A § 15(a) retention policy is published on the public website.

Step 7 — A nightly cron destroys embeddings whose destruction_due_at has passed,
         logs the destruction event, and verifies the storage key is unrecoverable.
```

### 2.6 § 15(b) consent — worked disclosure text

```
Acme Support uses voice recognition to confirm your identity when you call.
This saves time by letting you skip some security questions.

If you choose to enroll:
  * We will create a mathematical representation of your voice — a “voiceprint.”
    This is a biometric identifier under Illinois law (740 ILCS 14).
  * We will use the voiceprint ONLY to verify your identity when you call our
    support line. We will not use it for marketing, sell it, or share it with
    any third party except as required by law.
  * We will store the voiceprint for up to three years after your last call to
    this support line, or until you ask us to delete it — whichever comes first.
    Our full biometric retention policy is at acme.example.com/biometric-policy.

If you do NOT want to enroll:
  * Say “no thanks” or press 2. We will not create a voiceprint. You can still
    use our support line; we will verify your identity with security questions.

To enroll, say “yes, enroll” or press 1.
```

All four § 15(b) disclosures (purpose, duration, use) plus a clear opt-out are present. The record of consent captures the audio (or web signature), the version of the disclosure, and the caller's response.

### 2.7 Illinois database schema (overlay on the exercise-01 schema)

```sql
CREATE TABLE biometric_consent_il (
  id                   BIGSERIAL PRIMARY KEY,
  caller_id            TEXT        NOT NULL,
  phone_e164           TEXT        NOT NULL,
  state                TEXT        NOT NULL,           -- 'IL'
  purpose              TEXT        NOT NULL,           -- 'speaker_verification'
  disclosure_version   TEXT        NOT NULL,
  disclosure_text      TEXT        NOT NULL,
  retention_policy_url TEXT        NOT NULL,
  retention_window     INTERVAL    NOT NULL DEFAULT INTERVAL '3 years',
  captured_at          TIMESTAMPTZ NOT NULL,
  capture_method       TEXT        NOT NULL,           -- 'ivr_voice' | 'ivr_dtmf' | 'web_esign'
  consent_audio_ref    TEXT,                           -- storage URI for the "yes" audio
  revoked_at           TIMESTAMPTZ,
  CONSTRAINT state_il CHECK (state = 'IL')
);

CREATE TABLE voiceprint (
  id                     UUID PRIMARY KEY,
  caller_id              TEXT        NOT NULL,
  consent_record_id      BIGINT      NOT NULL REFERENCES biometric_consent_il(id),
  embedding              BYTEA       NOT NULL,         -- or a pgvector column
  model_version          TEXT        NOT NULL,
  extracted_at           TIMESTAMPTZ NOT NULL,
  last_match_at          TIMESTAMPTZ,
  destroy_due_at         TIMESTAMPTZ NOT NULL,
  destroyed_at           TIMESTAMPTZ,
  destruction_log_ref    TEXT
);

CREATE INDEX voiceprint_due_scan
  ON voiceprint(destroy_due_at)
  WHERE destroyed_at IS NULL;
```

A **destroy-due scan** runs at least daily, destroying embeddings whose `destroy_due_at < now()`. The destruction event is logged with a signed reference; the row remains for audit (with `embedding = NULL`) until retention of the *log* expires.

### 2.8 Dial-time enforcement — state-aware

Extend the exercise-01 `can_dial` function:

```python
# state_rules.py
from datetime import datetime
import pytz
from dataclasses import dataclass

@dataclass
class StateRule:
    tz_window: tuple[int, int]        # inclusive start, exclusive end (24h)
    recording_all_party: bool
    biometric_statute: str | None     # "BIPA" | "CUBI" | "CEMA" | "MHMDA" | None
    private_right_of_action: bool
    pre_suit_notice_days: int | None  # Florida FTSA = 15; Oklahoma TSA = 0

STATE_RULES: dict[str, StateRule] = {
    "IL": StateRule((8, 21), True, "BIPA", True, None),
    "FL": StateRule((8, 20), True, None,  True, 15),
    "OK": StateRule((8, 20), False, None, True, 0),
    "WA": StateRule((8, 21), True, "WABIS/MHMDA", True, None),
    "TX": StateRule((9, 21), False, "CUBI", False, None),
    "CA": StateRule((8, 21), True, "CCPA/SPI", False, None),
    "CT": StateRule((9, 21), True, None, True, None),
    "PA": StateRule((8, 21), True, None, True, None),
    "MA": StateRule((8, 20), True, None, True, None),
    # ...
}

async def gate_state(phone_e164: str, now_utc: datetime, campaign):
    state = await phone_state.lookup(phone_e164)
    rule = STATE_RULES.get(state)
    if rule is None:
        return None                          # defaults to federal
    tz = pytz.timezone(phone_tz.lookup(phone_e164))
    local = now_utc.astimezone(tz)
    start, end = rule.tz_window
    if local.hour < start or local.hour >= end:
        return "state_time_of_day"
    if rule.recording_all_party and not campaign.opener_discloses_recording:
        return "all_party_recording_required"
    if rule.biometric_statute == "BIPA" and campaign.uses_voiceprint:
        if not await biometric_consent.is_active(phone_e164, "IL"):
            return "bipa_consent_missing"
    return None
```

The gate returns `None` for "allow" and a reason string for "block." A block reason is a structured log entry, not a user-facing error message.

### 2.9 Decision rationale

**Why the matrix is organized by axis instead of by state.** A state matrix organized state-first encourages copy-paste coverage and masks the fact that a single compliance decision (e.g., "should we offer voice authentication?") depends on *three* independent axes. Organizing by axis lets you audit each axis independently and discover gaps (e.g., "we handle recording consent correctly in IL but we don't do so in MA, where it is equally required").

**Why the Illinois path is treated as biometric-first, not telemarketing-first.** The telemarketing analogue in IL (ATDA, 815 ILCS 305) has limited private enforcement and is a modest-risk statute. BIPA, by contrast, has produced **nine-figure settlements** (e.g., Facebook, TikTok) and is driven by a plaintiff's bar that specifically targets voice-AI vendors. The dominant risk in Illinois is the biometric axis.

**Why STT alone is not biometric collection.** The BIPA definition requires a biometric *identifier* or *information derived from an identifier* — i.e., something that can later be used to identify the person. A transcript of what someone said does not identify them; a speaker embedding does. This distinction is load-bearing and should be defended in design documents.

**Why "voice login" is the highest-exposure feature.** Voice login is textbook speaker verification: an enrollment voiceprint, a recognition voiceprint, and a match score. Every call triggers at least two voiceprints. Even under the 2024 Cothron fix, the enrollment is one § 15(b) event that must be fully consented. The feature should not ship into Illinois without explicit § 15(b) flow (see §2.6) and a published § 15(a) policy.

**Why the matrix is a design artifact, not a test fixture.** The matrix is reviewed every quarter by in-house counsel and every state-level enforcement update is applied to it. The dial-time code reads from the matrix; the matrix does not read from the code. This separation keeps legal review out of the hot path.

## 3. Validation steps

1. **Matrix review.** Walk the matrix with a licensed attorney in the three highest-risk states (IL, FL, CA). Spot-check the three axes for correctness.
2. **Per-axis unit tests.** For each state in the matrix, write unit tests covering (a) correct dial-time window; (b) correct recording-consent treatment; (c) correct biometric gate behavior.
3. **Illinois end-to-end.**
   - Simulate an inbound call from an IL area code with no biometric consent on file. Attempt to extract a voiceprint. Confirm the gate blocks and the embedding is never written.
   - Simulate the same with a `biometric_consent_il` row active. Confirm the voiceprint is extracted, tagged with `consent_record_id`, and `destroy_due_at` is set to `now + 3y` or the "initial purpose satisfied" date — whichever is sooner.
3. **Retention scan.** Insert a voiceprint with `destroy_due_at = now - 1d`. Run the destroy-due scan. Confirm the embedding bytes are zeroed, the `destroyed_at` timestamp is set, and the destruction log is written.
4. **All-party recording audit.** For every all-party state in the matrix, call-record a sample agent interaction. Transcribe the first 15 seconds. Verify the "this call is being recorded" disclosure is present *before* any silence-detected caller speech.
5. **Discovery drill.** Pick a voiceprint record at random. Produce: (a) the consent record it was derived from; (b) the disclosure text version; (c) the storage and destruction schedule; (d) the published retention policy URL. If any artifact is missing, the record is not defensible under § 15(a)–(b).
6. **Geolocation robustness.** Test a California-area-code number dialing from an Illinois device, and the reverse. Confirm the gate falls back to a conservative choice (e.g., apply BIPA when the *billing address* on file is in Illinois).
7. **Opt-out propagation (IL).** Caller opts out of voiceprint mid-call ("stop using my voice"). Confirm (a) consent is marked revoked; (b) any in-flight embedding is discarded; (c) a destruction event is queued for already-persisted embeddings.
8. **Matrix freshness.** CI fails if the matrix's `last_reviewed_at` field is older than 90 days.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Three-axis framing | 10 % | Candidate separates telemarketing, recording, and biometric axes rather than lumping them | Explains why axis-first scales better than state-first |
| Sample matrix coverage | 10 % | Matrix covers at least 10 states, including IL, FL, CA, TX, WA, OK | 25+ states with citations; matrix versioned and dated |
| BIPA definition handling | 10 % | Candidate correctly identifies voiceprint as a biometric identifier under § 10 | Distinguishes voiceprint from STT; explains the derivation-of-identifier edge |
| § 15(b) consent flow | 15 % | Disclosure covers purpose, duration, use; captures affirmative consent before extraction | Versioned disclosure + hash; audit-reproducible consent record |
| § 15(a) policy + retention | 10 % | Public policy exists; retention window ≤ 3 years from last interaction; destroy-due scan runs ≥ daily | Policy references the model and the storage locus; destruction is cryptographically verifiable |
| Cothron / SB 2979 awareness | 5 % | Candidate names the ruling and the 2024 statutory fix | Explains the risk model ("a single violation under current law, but rulings may shift") |
| Dial-time state gate | 15 % | A single code path consults a per-state rule table at dial time | Rule table is versioned; CI alerts on staleness; fall-back behavior is conservative-by-default |
| Recording-consent integration | 10 % | Opening disclosure is dynamic per destination state | Delay STT until disclosure is played in all-party states |
| Ops: destruction and audit | 10 % | Daily destruction cron; destruction event logged | Destruction audit log is immutable; sampled quarterly |
| Rationale document | 5 % | Candidate justifies axis-first framing, the STT-vs-voiceprint distinction, and the conservative-geolocation fallback | Rationale sits alongside the code as `DECISION.md` |

Fail = BIPA-section coverage missing OR dial-time gate missing OR total < 70 %.

## 5. Common mistakes

- **Treating "voiceprint" as a synonym for "audio recording."** A WAV file is not a voiceprint; a speaker embedding is. Conflating the two inflates scope needlessly and buries the actually-regulated artifact.
- **Assuming STT retention triggers BIPA.** Transcription is text production; it does not create an identifier. Written clearly in the design document, this distinction defuses a common reviewer objection.
- **Enrolling voiceprints silently.** If voice login is quietly initialized by the agent (e.g., every call is enrolling in the background), the collection is unconsented. BIPA § 15(b) consent must precede the first extraction, not follow it.
- **Only applying BIPA when the phone number is Illinois.** The caller's *location* matters. A caller from a 312 area code visiting Florida is still an Illinois resident for BIPA purposes if their consent is being collected while they are in Illinois; a caller from a Florida area code whose billing address is in Illinois is a BIPA risk. Default to apply BIPA when *any* signal places the caller in Illinois.
- **Omitting the duration in § 15(b) disclosure.** All three components (purpose, duration, use) are required. A disclosure that lists purpose and use but is silent on retention fails § 15(b).
- **No published retention policy.** § 15(a) requires a *publicly available* written policy. A version stored only in internal Confluence fails the public-availability test.
- **Destruction schedule tied to "end of contract" with no fallback.** The statute requires destruction no later than three years after the last interaction. A policy that keeps embeddings "for the life of the business relationship" exceeds the statutory maximum once three years pass without contact.
- **Confusing the Florida FTSA pre-suit notice with a safe harbor.** The 2023 FTSA amendment added a 15-day notice-and-cure period, but curing only avoids *statutory* damages for that caller. Continued violations against other callers still accrue.
- **Treating "one-party" as the national default.** Twelve-plus states are all-party. If you don't know the destination state at dial time, do not record (or disclose recording in the opener and accept that the call may be legally two-party-consented by notice).
- **Reusing TCPA consent for biometric collection.** TCPA consent authorizes *calling*; it does not authorize *voiceprint extraction*. BIPA requires its own consent artifact.
- **Letting marketing use biometric consent purposes verbatim.** "To improve our services" is too vague for § 15(b) purpose disclosure. The purpose must be concretely tied to the biometric use case.
- **Forgetting that Washington's MHMDA expands biometric-health scope.** Voice features that infer health conditions (mental state, cognitive decline, respiratory signals) fall under MHMDA even if they would not under BIPA.
- **No Cothron/SB 2979 notation in the risk register.** A board-ready risk register should identify the current state of the per-scan accrual question and the plan if the current legislative fix is challenged.

## 6. References

Primary — US state statutes:

- Illinois BIPA — 740 ILCS 14 — https://www.ilga.gov/legislation/ilcs/ilcs3.asp?ActID=3004
- Texas CUBI — Tex. Bus. & Com. Code § 503.001 — https://statutes.capitol.texas.gov/Docs/BC/htm/BC.503.htm
- Washington RCW 19.375 (biometric identifiers, commercial) — https://app.leg.wa.gov/RCW/default.aspx?cite=19.375
- Washington My Health My Data Act (RCW 19.373) — https://app.leg.wa.gov/RCW/default.aspx?cite=19.373
- California CCPA/CPRA, Cal. Civ. Code § 1798.140 — https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?sectionNum=1798.140.&lawCode=CIV
- Florida FTSA — Fla. Stat. § 501.059 — https://www.flsenate.gov/Laws/Statutes/2023/0501.059
- Oklahoma Telephone Solicitation Act — 15 O.S. § 775C.1 — https://www.oscn.net/applications/oscn/DeliverDocument.asp?CiteID=486946
- Washington CEMA — RCW 19.190 — https://app.leg.wa.gov/RCW/default.aspx?cite=19.190
- Illinois ATDA — 815 ILCS 305 — https://www.ilga.gov/legislation/ilcs/ilcs3.asp?ActID=2503

Primary — case law and legislative updates:

- *Rosenbach v. Six Flags*, 2019 IL 123186 — https://courts.illinois.gov/Resources/f4a3f915-6a48-4f63-b2e1-6b3e4f2b6e4f/123186.pdf <!-- needs-research: confirm slip URL from Illinois Courts website -->
- *Cothron v. White Castle*, 2023 IL 128004 — https://ilcourtsaudio.blob.core.windows.net/antilles-resources/resources/2d2f4b08-bddb-4b87-9f04-5f5a1e86b4e2/Cothron%20v.%20White%20Castle%20System%2C%20Inc.%2C%202023%20IL%20128004.pdf <!-- needs-research: confirm slip URL -->
- Illinois Public Act 103-0769 (SB 2979, 2024 BIPA accrual amendment) — https://www.ilga.gov/legislation/publicacts/fulltext.asp?Name=103-0769

Standards, governance, and practitioner references:

- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1: Generative AI Profile — https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- VeriSwarm Trust Center — https://veriswarm.ai/trust (practitioner example of publishing biometric-handling policies in a trust portal)

Source policy note. US state biometric law is a rapidly moving target. Every citation in this solution must be re-pulled against the current state code before shipping, and the Illinois matrix in particular should be reviewed each quarter against pending Illinois Supreme Court and federal appellate decisions on BIPA.
