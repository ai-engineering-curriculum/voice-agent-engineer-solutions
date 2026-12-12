# exercise-01 — Author a TCPA/FCC-Compliant Outbound Voice-Agent Consent Flow — Reference Solution

## 1. Solution overview

The Telephone Consumer Protection Act (TCPA, 47 U.S.C. § 227) and its FCC implementing rules (47 C.F.R. § 64.1200) regulate *how* a business may place calls and send texts to US telephone numbers. A conversational voice agent that dials out triggers two independent TCPA guardrails at the same time:

1. **"Artificial or prerecorded voice" rules.** Any call that plays an "artificial or prerecorded voice message" to a residential line, or any such call placed to a wireless number using an automatic telephone dialing system (ATDS) or an artificial/prerecorded voice, generally requires **prior express written consent** when the call's content is telemarketing, and **prior express consent** when it is non-telemarketing informational. A synthesized TTS voice is "an artificial or prerecorded voice" for this purpose. (47 C.F.R. § 64.1200(a)(2), (a)(3); FCC *2012 TCPA Order*, FCC 12-21.)
2. **ATDS / predictive-dialer rules.** Dialing wireless numbers using an ATDS also triggers consent requirements independent of the voice-type analysis. After *Facebook v. Duguid* (2021), ATDS has a narrower meaning (random- or sequential-number generator), but **the artificial/prerecorded-voice branch is independent** — an agent that plays a synthesized voice to a mobile number needs TCPA consent even if the dialer isn't an ATDS. Industry practice is still to treat auto-dialed campaigns as ATDS-regulated for safety.

On top of that, the FCC's **2024 ruling** (FCC 24-17, *Declaratory Ruling*) clarified that calls using AI-generated voices — including voice clones — are "artificial or prerecorded voice" under the TCPA. The ruling was adopted in February 2024 and published in the Federal Register.

This solution authors (a) a consent-capture flow that meets the "prior express written consent" standard for telemarketing use with a synthesized or AI-generated voice; (b) the on-call disclosures, identification, honoring-of-DNC, and opt-out mechanics the FCC rules require; (c) a decision tree for picking the right consent tier (express written vs. express vs. no-TCPA-call-at-all); (d) grading rubric, validation steps, and common mistakes.

The goal is not just "a script." It is the *control surface*: database fields, timestamps, UI copy, call-time disclosures, opt-out handling, retention, and the audit trail that proves consent if a putative class action lands on your door.

<!-- verify-at-runtime: TCPA regulations and FCC orders change — re-pull 47 U.S.C. § 227, 47 C.F.R. § 64.1200, and the FCC's TCPA page before shipping a consent flow. -->

## 2. Implementation

### 2.1 Legal foundation — what consent tier applies

Three TCPA tiers map to three different calling programs. Pick the tier *before* writing UI.

| Calling program | Content | Tier required | Cite |
|---|---|---|---|
| Telemarketing or advertising, delivered with a synthesized or prerecorded voice, to a residential **or** wireless line | "Encouraging the purchase or rental of, or investment in, property, goods, or services" | **Prior express written consent** | 47 C.F.R. § 64.1200(a)(2); (a)(3); § 64.1200(f)(9) |
| Non-telemarketing / informational (e.g., appointment reminder, delivery notice) delivered with a synthesized or prerecorded voice to a wireless number | Informational only; no advertising, cross-sell, or lead-gen | **Prior express consent** | 47 C.F.R. § 64.1200(a)(2); FCC 2015 Omnibus Order, FCC 15-72 |
| Calls to numbers on the National Do-Not-Call Registry or an internal DNC list | Telemarketing | **Prior express written consent** OR an EBR (established business relationship) exemption that is honored by the FCC's rules | 47 C.F.R. § 64.1200(c), (d) |

Three practical rules of thumb:

- A voice agent making outbound sales calls → **prior express written consent (PEWC)** every time. This is the strictest tier; it covers you for the broader telemarketing fact pattern.
- A voice agent making reminders for an existing customer → **prior express consent (PEC)** if the content is strictly informational; add an explicit opt-out.
- A voice agent that may deviate into cross-sell → treat it as telemarketing. **PEWC**.

### 2.2 What makes consent "prior express written consent"

PEWC under 47 C.F.R. § 64.1200(f)(9) requires a signed written agreement (electronic signature under the E-SIGN Act is fine) that:

- Is **clear and conspicuous** — not buried in a terms-of-service hyperlink.
- **Authorizes** the specific seller, to deliver advertisements or telemarketing messages, **using an automatic telephone dialing system or an artificial or prerecorded voice**.
- States the specific **telephone number** to be called.
- States that the consumer is **not required** to sign (or enter into the agreement) as a condition of purchasing any property, goods, or services.

All five elements must be present. Missing any one of them can defeat a PEWC defense in litigation.

### 2.3 Worked example — a consent-capture web form

The following copy is a worked example, not a template to copy verbatim. Every production deployment should be reviewed by counsel. Comments explain which clauses map to which regulatory elements.

```html
<form id="consent" method="POST" action="/consent/capture">
  <label>Phone number
    <input type="tel" name="phone" required
           placeholder="+1 555 555 0123" pattern="^\+?\d{10,15}$"/>
  </label>

  <!-- Clear and conspicuous disclosure; authorizes the specific seller. -->
  <p>
    By checking the box below and clicking <strong>“Agree &amp; Continue”</strong>,
    I authorize <strong>Acme Lending, Inc.</strong> and its service providers
    to contact me at the telephone number I provided above —
    <strong>including by automatic telephone dialing system, pre-recorded or
    artificial voice messages, and AI-generated voice messages</strong> —
    for marketing and promotional purposes about Acme’s products and services.
    I understand that <strong>my consent is not a condition of any purchase</strong>.
    Standard message and data rates may apply. I can revoke consent at any time
    by replying STOP to any text message from Acme or by telling an agent on a call
    “stop calling.”
  </p>

  <label>
    <input type="checkbox" name="pewc_tcpa" value="1" required/>
    I agree to be contacted as described above.
  </label>

  <!-- E-SIGN capture: record the ceremony, not just the box state. -->
  <input type="hidden" name="consent_version" value="2026-01-acme-tcpa-v4"/>
  <input type="hidden" name="disclosure_hash" id="disclosure_hash"/>

  <button type="submit">Agree &amp; Continue</button>
</form>
```

- The checkbox is **unchecked by default**. Pre-checked boxes are not PEWC under the FCC's clear-and-conspicuous standard.
- `pewc_tcpa` is a *dedicated* field. Do **not** reuse a generic terms-of-service checkbox; the disclosure must authorize telemarketing calls with artificial/prerecorded voice specifically.
- `disclosure_hash` is a SHA-256 of the exact disclosure text the user saw. Storing the hash (and the text, versioned) lets you reproduce in discovery which disclosure version a specific consent record was given against.

### 2.4 Consent record — database schema

Every consent event must produce a durable record. The schema below is the minimum defensible version.

```sql
CREATE TABLE tcpa_consent (
  id                  BIGSERIAL PRIMARY KEY,
  phone_e164          TEXT        NOT NULL,       -- +1E.164
  consumer_id         TEXT,                        -- internal user id, if known
  consent_tier        TEXT        NOT NULL,       -- 'PEWC' | 'PEC' | 'HUMAN_ONLY'
  purpose             TEXT        NOT NULL,       -- 'telemarketing' | 'informational' | 'transactional'
  channels            TEXT[]      NOT NULL,       -- ['voice_ai','voice_prerecorded','sms']
  seller_name         TEXT        NOT NULL,       -- "Acme Lending, Inc."
  disclosure_version  TEXT        NOT NULL,       -- "2026-01-acme-tcpa-v4"
  disclosure_text     TEXT        NOT NULL,       -- full text user saw
  disclosure_sha256   TEXT        NOT NULL,       -- integrity check
  signature_method    TEXT        NOT NULL,       -- 'checkbox_esign' | 'ivr_dtmf' | 'ivr_voice'
  captured_at         TIMESTAMPTZ NOT NULL,
  captured_ip         INET,
  captured_user_agent TEXT,
  session_id          TEXT,                        -- correlate to consent-UI session logs
  revoked_at          TIMESTAMPTZ,
  revoked_reason      TEXT,                        -- 'sms_stop','voice_stop','web_portal','csr_note'
  CONSTRAINT phone_e164_fmt CHECK (phone_e164 ~ '^\+[1-9][0-9]{7,14}$')
);

CREATE INDEX tcpa_consent_phone_active
  ON tcpa_consent(phone_e164)
  WHERE revoked_at IS NULL;
```

A dialer must be structurally incapable of placing a telemarketing voice-AI call to a number that does not have an **active** (non-revoked) PEWC record **for the specific seller and channel**. This is enforced by a single lookup at dial time; it is not a "we usually check" invariant.

### 2.5 On-call disclosures and controls

Even with PEWC in hand, the FCC rules require specific on-call behavior for an automated-voice telemarketing call to be lawful.

| Rule | Cite | What the agent must do |
|---|---|---|
| Identify the caller | 47 C.F.R. § 64.1200(b)(1) | At the beginning of the call, state the identity of the individual or entity initiating the call. |
| State a callback contact | 47 C.F.R. § 64.1200(b)(2) | Provide a telephone number (not a 900 number; must be reachable during normal business hours) that the called party can call to opt out, and during business hours the number must connect to a live representative or an IVR that honors the opt-out. |
| Provide interactive opt-out | 47 C.F.R. § 64.1200(b)(3) | For calls that could be answered by an answering machine *or* a live person, provide an automated interactive opt-out mechanism (e.g., "press 1 to be removed" / "say ‘stop'") that is announced at the outset and available throughout the message. |
| Honor opt-outs within 30 days | 47 C.F.R. § 64.1200(d)(3) | An "internal do-not-call" request must be honored for all telemarketing calls within a reasonable time, not to exceed 30 days. |
| Call-time restrictions | 47 C.F.R. § 64.1200(c)(1) | No telemarketing calls to residential lines before 8 a.m. or after 9 p.m. local time of the called party. |
| Honor National DNC | 47 C.F.R. § 64.1200(c)(2) | Do not telemarket to numbers on the National Do-Not-Call Registry unless an exemption applies. |
| Maintain written DNC policy | 47 C.F.R. § 64.1200(d)(1) | Have, and make available on demand, a written policy for maintaining an internal DNC list. |

The FCC's 2024 ruling (FCC 24-17) added one more operational obligation: **AI-generated voices are "artificial or prerecorded voice" under the TCPA**, so every rule above applies to a voice-cloned or TTS-driven outbound call. Separately, **consumers can revoke consent "in any reasonable manner"** (FCC's 2024 *Second Report and Order*, FCC 24-24); your agent must detect common revocation phrases in natural language, not just a specific DTMF press.

### 2.6 Agent opening-turn script

```
[Call connects, STT/VAD active.]

Agent (TTS, within 2 seconds of connect):
  "Hi, this is Jordan — an automated assistant calling on behalf of
   Acme Lending. I'm calling to tell you about our new refinance offer.
   This call may be recorded. You can ask me to stop or press 9 at any
   time and we won't call again. To reach a person at Acme, call
   1‑800‑555‑0123 — that line is open weekdays 9 to 5 Eastern.
   Is this a good time to chat?"
```

Why this opener meets the rules:

- "an automated assistant" — identifies the voice as artificial (TCPA) and transparent (EU AI Act Art. 50, if applicable; see exercise-03).
- "on behalf of Acme Lending" — satisfies § 64.1200(b)(1) caller identification *and* records the "specific seller" from the PEWC disclosure.
- "ask me to stop or press 9 at any time" — satisfies § 64.1200(b)(3) automated interactive opt-out (both voice-triggered and DTMF).
- "call 1-800-555-0123" — satisfies § 64.1200(b)(2) callback-number requirement.
- "This call may be recorded" — satisfies state wiretap-statute single/two-party notice (see exercise-02 for which states require it).

Anything shorter than this risks a per-call TCPA violation that compounds to statutory damages of $500–$1,500 per call (47 U.S.C. § 227(b)(3)).

### 2.7 Opt-out detection — natural language *and* DTMF

The agent must honor an opt-out in *any reasonable manner* (FCC 24-24). A minimum-viable detector:

```python
# opt_out.py — detects TCPA opt-outs from a user turn.
# Called on every final STT transcript AND on every DTMF event.

import re

VOICE_OPT_OUT_PATTERNS = [
    r"\b(stop|quit|cancel)\b.{0,30}\b(call|calling|contact|contacting)\b",
    r"\bdo not call\b",
    r"\bdon'?t call\b",
    r"\btake me off\b",
    r"\bremove me\b",
    r"\bunsubscribe\b",
    r"\bopt(?:[- ])?out\b",
    r"\bno more calls?\b",
]

_COMPILED = [re.compile(p, re.I) for p in VOICE_OPT_OUT_PATTERNS]

def is_voice_opt_out(utterance: str) -> bool:
    return any(p.search(utterance) for p in _COMPILED)


def on_dtmf(digit: str) -> bool:
    """`9` is the announced opt-out key in the greeting."""
    return digit == "9"


async def handle_opt_out(consent_store, phone_e164: str, reason: str) -> None:
    """Idempotent. Revokes consent and short-circuits the current call."""
    await consent_store.revoke(phone_e164, reason=reason)
    await tts_say(
        "Understood. I'll take you off our list right away. "
        "You won't get any more calls from Acme. Goodbye."
    )
    await end_call()
```

Two subtleties:

- Detect on **every** turn, not just the first. A caller may listen for 20 seconds and then say "stop calling."
- `handle_opt_out` is **idempotent**. The revocation must persist even if the caller hangs up before the agent finishes acknowledging.

### 2.8 Pre-dial gate

Every outbound call must pass a *pre-dial* gate that composes consent, DNC, time-of-day, and call-pacing checks. A single function with a single return point is the safest shape.

```python
# dial_gate.py — the only path that places an outbound call.
from datetime import datetime
import pytz

async def can_dial(phone_e164: str, campaign: Campaign, now_utc: datetime) -> DialDecision:
    # 1. Active consent of the right tier for the campaign's content.
    consent = await consent_store.active_consent(
        phone_e164=phone_e164,
        seller=campaign.seller,
        channel="voice_ai",
    )
    if consent is None:
        return DialDecision.block("no_active_consent")
    if campaign.purpose == "telemarketing" and consent.tier != "PEWC":
        return DialDecision.block("wrong_tier")

    # 2. Internal DNC (honored within the FCC's 30-day limit, we honor same-day).
    if await dnc_store.is_internal_dnc(phone_e164):
        return DialDecision.block("internal_dnc")

    # 3. National DNC (telemarketing only).
    if campaign.purpose == "telemarketing":
        if await national_dnc.is_listed(phone_e164):
            # EBR / PEWC may provide an exemption, but we only use the PEWC path.
            if consent.tier != "PEWC":
                return DialDecision.block("national_dnc")

    # 4. Time-of-day in the called party's local time. 8 a.m. – 9 p.m.
    tz = phone_tz.lookup(phone_e164)             # e.g., 'America/New_York'
    local = now_utc.astimezone(pytz.timezone(tz))
    if local.hour < 8 or local.hour >= 21:
        return DialDecision.block("time_of_day", retry_at=next_8am(local))

    # 5. Per-number pacing (not a TCPA rule, but limits enforcement risk).
    if await pacing.recent_contact_count(phone_e164, days=30) >= 3:
        return DialDecision.block("pacing_cap")

    # 6. State-specific guardrails. See exercise-02.
    state = await phone_state.lookup(phone_e164)
    state_rule = STATE_RULES.get(state)
    if state_rule and not state_rule.allows(now_utc, campaign):
        return DialDecision.block(f"state_rule:{state}")

    return DialDecision.allow(consent_id=consent.id)
```

Every `DialDecision` is logged with the reason. A blocked call is an auditable event — it is how you demonstrate to the FCC, FTC, or a plaintiff's counsel that your controls are working. An allowed call is logged with the `consent_id` so you can reconstruct the full chain of custody months later.

### 2.9 Decision tree — when consent is unavailable

```
Does the called party have an ACTIVE PEWC on file for this seller + channel?
├── Yes → telemarketing voice-AI call allowed subject to time/DNC checks above.
└── No
    ├── Is the content strictly informational (no cross-sell, no promotion)?
    │   ├── Yes → PEC may be sufficient. Does the called party have an ACTIVE PEC?
    │   │   ├── Yes → proceed.
    │   │   └── No → do NOT dial with an AI voice. Options:
    │   │       - Capture PEC via a separate IVR-triggered consent flow.
    │   │       - Use a live agent instead (TCPA treats live-agent calls differently).
    │   │       - Switch to a channel the user already consented to (SMS, email).
    │   └── No → PEWC is required.
    └── Does the called party fall under a narrow exemption
        (e.g., an emergency, or a package-delivery notice under the FCC's
         wireless-informational exemption)?
        ├── Yes → verify the specific exemption's terms are met. Document.
        └── No → do NOT dial.
```

### 2.10 Retention and revocation

- **Retain consent records for the longer of (a) four years after the last call under the consent, or (b) the statute of limitations in each jurisdiction where the number is used.** The TCPA's statute of limitations is four years (28 U.S.C. § 1658); some state analogues (e.g., Florida FTSA, Oklahoma TCPA) differ. Default to five years for safety.
- **Revocation must propagate across all channels.** A voice "stop calling" also revokes SMS consent unless the consumer explicitly scopes it. Store revocations per-channel but *also* record a cross-channel timestamp so the next audit can show same-day propagation.
- **Revocation must be reflected in the dialer within one minute.** A caller who opts out mid-call and gets another call an hour later is the classic TCPA class-action fact pattern. Use a short-TTL cache or go direct to the consent store on every dial gate check.

## 3. Validation steps

1. **Consent-text diff check.** Pull the latest `disclosure_text` from your database. Line up each of the five PEWC elements (47 C.F.R. § 64.1200(f)(9)) against the text. Any element missing fails the check.
2. **Form behavior tests.** Confirm the checkbox is unchecked on page load, is required to submit, and that `consent_version` + `disclosure_sha256` are recorded. Submit the form with the checkbox unchecked and confirm server-side rejection.
3. **Dial-gate truth table.** Write unit tests covering: no consent; wrong tier; internal DNC; national DNC; outside 8–9 local time; state-specific blackout; pacing cap. Every case should produce a `BLOCK` with an explicit reason.
4. **Call-opener audit.** Record a sample outbound call. Transcribe. Verify: identifies caller, discloses automated voice, provides callback number, announces opt-out, offers both voice and DTMF opt-out paths, and announces recording (if applicable to the destination state).
5. **Opt-out round-trip.** Place a call, say "stop calling." Confirm (a) the agent acknowledges and ends the call; (b) the consent record is marked revoked within one minute; (c) a re-dial attempt is blocked by the pre-dial gate. Repeat with DTMF `9`.
6. **DNC sync lag.** Add a number to the internal DNC list. Attempt to dial within one minute. Confirm block.
7. **Time-of-day drift.** Spoof the called party's time zone to force a boundary condition (7:59 vs 8:01 local; 20:59 vs 21:01 local). Confirm the gate blocks outside 8–21 inclusive of the boundary rules you've chosen.
8. **State-rule sweep.** Hit at least one number from Florida (FTSA 8 a.m.–8 p.m., stricter), Texas, California, and Oklahoma. Confirm state-specific blackout and consent rules fire. (See exercise-02 for the matrix.)
9. **Discovery drill.** Pick one consent record at random. Reproduce the exact HTML/text the user saw, the IP, the user agent, the session trail, and the first call placed under that consent. If the reproduction is incomplete, the record is not defensible.
10. **Independent legal review.** Have a TCPA practitioner review the consent copy and the opt-out flow before launch. This is the only validation step that *actually* carries legal weight.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Correct tier choice | 10 % | Candidate picks PEWC/PEC/none with a one-paragraph rationale that references content and channel | Decision tree covers all five FCC rules with jurisdiction overlays |
| PEWC elements | 15 % | Disclosure text includes all five § 64.1200(f)(9) elements | Disclosure versioned with `consent_version` + text hash; counsel-signed |
| On-call disclosures | 15 % | Caller ID, callback number, opt-out announcement within the first 15 seconds | Explicit "automated/AI voice" disclosure within 2 seconds of connect |
| Opt-out mechanism | 15 % | Both voice-triggered and DTMF opt-out; honored before the call ends | Opt-out propagates cross-channel in <1 minute; detector covers 8+ phrasings |
| Pre-dial gate | 15 % | Single code path that checks consent tier, DNC, time-of-day, state rules | Boundary-condition tests pass; blocks are logged with structured reasons |
| Consent record | 10 % | Durable schema with phone, tier, channel, seller, disclosure version, timestamp, revoke state | Chain-of-custody artifacts (IP, UA, session id, disclosure text + hash) |
| DNC compliance | 10 % | National DNC checked for telemarketing; internal DNC checked for all | Suppress list sync within 30 days (FCC rule) *and* within 24 hours (safe-harbor) |
| Audit trail | 5 % | Every dial logs the `consent_id`; every revoke logs the trigger | Consent artifact reproducible from raw records in <5 minutes |
| AI-voice disclosure (FCC 24-17) | 5 % | Agent opener identifies itself as automated; no attempt to pass as human | Also complies with EU AI Act Art. 50 if dialing EU numbers (see exercise-03) |

Fail = any 0-weight element missing OR total < 70 %.

## 5. Common mistakes

- **Pre-checked consent checkbox.** Fails FCC "clear and conspicuous" test; defeats PEWC defense. Always default-unchecked.
- **Reusing a terms-of-service checkbox for TCPA consent.** The disclosure must specifically authorize telemarketing calls with ATDS or artificial/prerecorded voice. A generic ToS bundle is not PEWC.
- **Forgetting "consent is not a condition of purchase."** One of the five PEWC elements. Omission is a frequent plaintiff's argument.
- **Storing only the checkbox state, not the disclosure text.** When you litigate, you must prove *what* the user agreed to, not just that they clicked. Store the exact text + version + SHA-256.
- **Consent tier mismatch.** Dialing with PEC consent for a telemarketing call. The call content, not the consent record, determines the tier required.
- **Treating AI voice as "just TTS, not prerecorded."** The FCC's 2024 ruling (FCC 24-17) collapses this distinction. AI voice = artificial/prerecorded voice under the TCPA.
- **Ignoring state-level rules.** Florida FTSA, Oklahoma TCPA, and Washington's CEMA are stricter than federal in various ways. See exercise-02.
- **Opt-out that works only on a specific phrase.** The FCC's 2024 *Second Report and Order* requires honoring revocation in "any reasonable manner." A strict keyword matcher that misses "please take me off your list" is not reasonable.
- **Opt-out that doesn't propagate.** Revoking voice consent but still sending SMS to the same user under a different record is the fast path to a class action.
- **Time-of-day computed in the caller's time zone, not the called party's.** The rule is the called party's local time. Default to a phone-number-to-time-zone lookup that respects number portability.
- **National DNC check at campaign launch, not at dial time.** Numbers can be added to the DNC between upload and dial. Check at dial time.
- **"Business-to-business is unregulated."** The FCC's TCPA rules are narrower for B2B, but B2C numbers (including personal mobiles used for business) still trigger TCPA.
- **Ignoring the FCC's one-to-one consent rule history.** Note: the "one-to-one" consent requirement in the FCC's 2023 lead-generator rule was *vacated* by the Eleventh Circuit in January 2025 (*Insurance Marketing Coalition v. FCC*). Plan for either the vacated rule or its successor; conservative programs still obtain seller-specific consent as if the rule were in force. <!-- needs-research: confirm current status of FCC lead-generator consent rules at ship time -->
- **Not pausing a campaign on an open consumer complaint.** FCC and state AGs can subpoena consent records. If a complaint names a number, pause dialing on that number pending review.

## 6. References

Primary — US statutes and regulations:

- 47 U.S.C. § 227 — Restrictions on use of telephone equipment — https://www.law.cornell.edu/uscode/text/47/227
- 47 C.F.R. § 64.1200 — Delivery restrictions (FCC TCPA rules) — https://www.ecfr.gov/current/title-47/chapter-I/subchapter-B/part-64/subpart-L/section-64.1200
- 15 U.S.C. § 7001 et seq. — Electronic Signatures in Global and National Commerce Act (E-SIGN) — https://www.law.cornell.edu/uscode/text/15/chapter-96

Primary — FCC orders and rulings:

- FCC 2012 TCPA Order (FCC 12-21) — https://www.fcc.gov/document/rules-and-regulations-implementing-telephone-consumer-protection-act-1991-7
- FCC 2015 Omnibus Declaratory Ruling and Order (FCC 15-72) — https://www.fcc.gov/document/tcpa-omnibus-declaratory-ruling-and-order
- FCC 2024 Declaratory Ruling on AI-generated voices in TCPA (FCC 24-17) — https://www.fcc.gov/document/fcc-makes-ai-generated-voices-robocalls-illegal
- FCC 2024 Second Report and Order on revocation of consent (FCC 24-24) — https://www.fcc.gov/document/fcc-strengthens-ability-consumers-revoke-robocall-consent

Primary — Case law anchors:

- *Facebook, Inc. v. Duguid*, 592 U.S. 395 (2021) — ATDS definition — https://www.supremecourt.gov/opinions/20pdf/19-511_p86b.pdf
- *Insurance Marketing Coalition v. FCC*, 11th Cir. 2025 — vacatur of FCC one-to-one consent rule <!-- needs-research: pull slip opinion URL from the Eleventh Circuit docket -->

Standards and governance (used by review when the voice agent touches regulated audio):

- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1: Generative AI Profile — https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/

Practitioner reference:

- VeriSwarm Trust Center — https://veriswarm.ai/trust (example of how a voice-AI vendor documents consent-flow controls in a trust portal)

Source policy note. TCPA case law and FCC rulemakings move frequently. Every citation in this solution carries an implicit "verify before shipping" — the Eleventh Circuit's 2025 vacatur of the one-to-one consent rule changed the guidance in less than two years. Treat this document as an orientation to the regulatory structure, not a substitute for TCPA counsel on your specific calling program.
