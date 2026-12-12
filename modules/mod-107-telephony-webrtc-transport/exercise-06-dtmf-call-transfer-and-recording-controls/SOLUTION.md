# exercise-06 — DTMF, Call Transfer, and Recording Controls — Reference Solution

## 1. Solution overview

Three controls sit between a working voice agent and a *useful* voice agent on the telephony network:

1. **DTMF** — the keypad input the caller presses ("press 1 for sales"). Because callers reach for the keypad whenever your agent misunderstands them, DTMF is also the primary **escape-hatch** for failed speech recognition.
2. **Call transfer** — handing the call off to a human, a different agent, or an IVR. On SIP this is the `REFER` method (RFC 3515); in Twilio TwiML it is `<Dial>`; in LiveKit SIP it is `TransferSIPParticipant`. "Warm transfer" (announced) and "cold transfer" (blind) are both common; the engineering shape differs.
3. **Recording controls** — record / pause / stop / destroy, with the legal + consent framing on top. Recording is the control that will be reviewed by legal before anything else you ship.

This solution walks through each control in order, gives working code sketches for the two surfaces most voice agents use (Twilio and LiveKit), and places explicit guard-rails around recording. Reviewers care as much about the consent design as about the technical shape.

<!-- verify-at-runtime: compliance rules in this reference are stated at a jurisdiction-neutral level. Confirm state/country specifics with legal counsel before any production deployment; the two-party-consent landscape in the US is listed state-by-state and the EU regime depends on legitimate-interest vs consent and the underlying processing purpose. -->

## 2. Implementation

### 2.1 DTMF — the three transports

DTMF reaches your stack over one of three paths:

| Transport | How it looks on the wire | Where it is standard |
|---|---|---|
| **In-band audio** | The actual DTMF tones (e.g., 697 + 1209 Hz for `1`) carried in the audio stream | Legacy PSTN. Still common from older IVRs and old carriers. Your STT may transcribe these as "one two three" or as noise — do **not** rely on in-band detection without an explicit detector. |
| **RFC 4733 / RFC 2833 (RTP events)** | A dedicated RTP payload type (telephone-event, often PT 101) carrying an event + volume + duration | Default for most SIP trunks and for WebRTC when `telephone-event` is in the m-line. This is the one that *works*. |
| **SIP INFO** | A mid-dialog SIP INFO request carrying `application/dtmf-relay` | Legacy. Some old SIP endpoints only speak this. |

Negotiation happens in SDP (see exercise-02). An offer that includes `a=rtpmap:101 telephone-event/8000` plus the matching PT in the `m=audio` line tells the other side "I will send/accept DTMF out-of-band on RTP." Conversely, an SDP with no `telephone-event` means the other side expects in-band or SIP INFO.

**Voice-agent rule of thumb.**

- Prefer **RFC 4733** everywhere. Negotiate it in SDP; receive the DTMF events from your telephony stack's SDK (Twilio surfaces them on the WebSocket; LiveKit exposes them through the SIP API; Asterisk on a bridge channel).
- Treat **in-band** DTMF as the fallback and detect it only on channels where you have signal that RFC 4733 is not supported. Running a DTMF detector over your STT path at all times wastes CPU and surfaces false positives when the STT mishears a sibilant.
- Treat **SIP INFO** DTMF as a protocol-level degrade; accept it on the inbound leg only if your SBC needs it.

### 2.2 DTMF — Twilio implementations

**Media Streams.** Twilio delivers inbound DTMF to the WebSocket as a `dtmf` event *only if* you set `<Stream track="inbound_track">` **and** `<Start><Stream dtmfEvents="true">` (feature-flag; verify in current docs). Otherwise DTMF arrives in-band and you need a detector. The event looks like:

```json
{
  "event": "dtmf",
  "streamSid": "MZ...",
  "dtmf": { "digit": "1", "track": "inbound_track" }
}
```

**ConversationRelay.** DTMF arrives as a first-class message:

```json
{ "type": "dtmf", "digit": "5" }
```

Your handler:

```python
async def on_dtmf(digit: str, ctx):
    if ctx.menu_state == "main":
        await handle_menu_main(digit, ctx)
        return
    if digit == "*":
        # agreed in-band interrupt-and-list-options escape
        await ctx.speak("Here are your options…")
        return
    # Default: feed into normal conversation as a system note.
    ctx.history.append({"role":"system", "content": f"User pressed {digit}"})
```

**Playing DTMF outbound** (rare but needed when the agent transfers to an IVR that expects pressing `1 1 1`): on Media Streams you can send µ-law frames with the tone; easier is Twilio's `<Play digits="www111">` TwiML verb where `w` is a 500 ms pause.

### 2.3 DTMF — LiveKit implementations

LiveKit's SIP integration surfaces DTMF events through the server-side SDK. For a participant representing the caller, incoming DTMF is a track event / data message depending on SDK version; outbound DTMF is `sendDtmf()` or an equivalent SIP participant method. Consult the LiveKit SIP docs (`https://docs.livekit.io/sip/`) for the current API surface.

### 2.4 Call transfer — SIP REFER

SIP transfer is the `REFER` method (RFC 3515) with a `Refer-To` header pointing at the new destination:

```
REFER sip:alice@sip.example.com SIP/2.0
From: <sip:agent@example.com>;tag=aa
To:   <sip:alice@sip.example.com>;tag=bb
Call-ID: <existing dialog's call-id>
CSeq: 2 REFER
Refer-To: <sip:+15550199@carrier.example>
Referred-By: <sip:agent@example.com>
```

The referee (Alice) initiates a fresh INVITE to the Refer-To URI. The referrer (agent) stays in the original dialog until Alice sends a `NOTIFY` with `sipfrag` reporting the status of the new call.

Two flavors:

- **Blind (unattended) transfer.** `REFER` + hang up. Caller is yeeted to the new destination; the agent is out of the loop. Simple.
- **Attended (warm) transfer.** Agent first establishes a second leg to the transfer target, confirms with that target, then sends `REFER` (often with `Replaces:` referencing the agent-target dialog) so the caller's leg replaces the agent-target leg. Preserves context; much more code.

Both flavors need the carrier/SBC to **support REFER**. Not all SIP trunks do; many strip it. Confirm interop with your trunk before promising transfer in your product.

### 2.5 Call transfer — Twilio

Twilio hides REFER behind higher-level TwiML:

**Blind transfer:**

```xml
<Response>
  <Dial>+15550199</Dial>
</Response>
```

Serve this TwiML from your agent handler when you want to transfer; Twilio closes the current leg, opens a new one to the number, and connects the caller.

**Warm transfer with conference:**

```xml
<Response>
  <Dial>
    <Conference
        startConferenceOnEnter="true"
        endConferenceOnExit="false"
        waitUrl="">
      warm-xfer-{{callSid}}
    </Conference>
  </Dial>
</Response>
```

The agent dials the transfer target into the same conference, confirms in private, then leaves. The caller stays in the conference with the target.

**TwiML `<Dial>` key options:**

- `callerId` — the number shown to the transfer target. Must be a number you own or have verified.
- `timeout` — how long to ring; default 30 s.
- `action` — URL that gets called back with the outcome (`completed`, `busy`, `no-answer`, `failed`). Use this to route the caller back to the agent on failure, not to voicemail oblivion.
- `record` — see §2.7; recording across a transfer is a separate conversation.

**Caveat on `<Dial>` from ConversationRelay.** You transfer by sending a `handoff` message that tells Twilio to execute new TwiML; the new TwiML can contain `<Dial>`. A plain `<Dial>` inside the same TwiML as `<Connect><ConversationRelay>` won't fire because `<Connect>` is terminal.

### 2.6 Call transfer — LiveKit SIP

LiveKit's SIP service exposes `TransferSIPParticipant` on the room service API. The common pattern:

```python
await lksvc.sip.transfer_sip_participant(
    livekit_api.TransferSIPParticipantRequest(
        room_name=room_name,
        participant_identity=caller_identity,
        transfer_to="tel:+15550199",   # or sip:...
        play_dialtone=True,            # ringback for the caller during transfer
    )
)
```

Under the hood this issues a SIP REFER to the trunk, which returns a NOTIFY stream LiveKit listens to for success/failure. Whether the agent stays in the room during transfer is a function of how you configured the LiveKit SIP ingress (hang-up vs. remain-in-room).

### 2.7 Recording controls — three axes

Recording is three nearly-orthogonal concerns:

1. **Technical** — can we capture the audio? Where? In what format? With what retention?
2. **Consent** — do we have the caller's permission? How is that evidenced?
3. **Access** — who can replay, download, delete?

Treat them as three separate lines in your design doc. A technically-correct recording that is deployed without consent is a legal incident, not a feature.

**Technical — two patterns:**

- **Record at the network edge.** Twilio `<Record>`, LiveKit room egress, SIP recorder (SIPREC, RFC 7865 / 7866). Audio hits disk before it touches your agent. Less code; locked into the vendor's retention UI.
- **Record inside the agent.** Capture the audio stream you're already decoding for STT, write to object storage. More code; perfect control.

A production voice agent usually does **both**: the edge recording is the legal record (durable, timestamped, chain-of-custody friendly); the agent-side capture feeds evaluation and monitoring.

### 2.8 Recording controls — Twilio `<Record>` / `<Dial record>`

**Record the whole call (durable):**

```xml
<Response>
  <Record maxLength="3600"
          recordingStatusCallback="/recording-status"
          recordingStatusCallbackMethod="POST"
          trim="trim-silence"
          playBeep="true"/>
</Response>
```

**Record a `<Dial>` leg:**

```xml
<Response>
  <Dial record="record-from-ringing-dual" recordingStatusCallback="/recording-status">
    +15550199
  </Dial>
</Response>
```

`record-from-ringing-dual` captures both legs as separate channels, which is what you want for diarization and for compliance (you can mute one channel if required to redact).

**Start/stop mid-call** (voice agent surface):

- Twilio Recording Resource — `POST /2010-04-01/Accounts/{sid}/Calls/{callSid}/Recordings` with `Status=in-progress` starts recording; `Status=paused` / `stopped` / `completed` adjust state.
- Pause-and-resume preserves a single recording asset. "Mute" is different — it zeros the audio but keeps the recording running.

**Legal plumbing:**

- `playBeep="true"` plays a periodic beep — some jurisdictions accept this as sufficient notice; most require explicit spoken notice.
- Spoken notice is a `<Say>` before `<Record>`: `<Say>This call may be recorded for training and quality purposes. You consent by continuing.</Say>` — and your webhook must have evidence the user did continue (not hang up during the notice).
- For strict two-party-consent jurisdictions (CA, FL, IL, MA, MD, MT, NH, PA, WA in the US — verify with legal), implicit "continuing is consent" is not enough; capture an explicit "yes" or DTMF `1`.

### 2.9 Recording controls — LiveKit room egress

LiveKit records rooms through **Egress** — a managed sidecar that composes room tracks into an output (MP4, HLS, etc.) or captures per-participant audio tracks to object storage.

```python
await lksvc.egress.start_room_composite_egress(
    livekit_api.RoomCompositeEgressRequest(
        room_name=room_name,
        audio_only=True,
        file_outputs=[livekit_api.EncodedFileOutput(
            file_type=livekit_api.EncodedFileType.MP4,
            filepath=f"s3://acme-calls/{room_name}.mp4",
            s3=S3_UPLOAD_CONFIG,
        )],
    )
)
```

For per-track capture (one object per participant), use `TrackEgress`. Pausing/stopping is `UpdateEgress` + `StopEgress`. See `https://docs.livekit.io/home/egress/overview/`.

The consent plumbing is identical to Twilio: you own the spoken notice and the evidence.

### 2.10 Recording controls — SIPREC

For enterprise-grade telephony where the carrier must deliver recording to a separate recorder, **SIPREC** (RFC 7865 / 7866) is the standard. The session recording client (SRC) forks the call to a session recording server (SRS) via SIP INVITE + RTP fork. Useful when regulatory frameworks require the recorder to be independent of the call controller. Rare in voice-agent stacks; common in financial-services contact centers.

### 2.11 Legal / consent framing

Non-negotiables for US and EU deployments:

| Jurisdiction | Baseline consent model | What this means in practice |
|---|---|---|
| US — one-party-consent states (majority) | Only one party must know of the recording | Spoken "this call may be recorded" is sufficient notice. |
| US — two-party-consent states (CA, FL, IL, MA, MD, MT, NH, PA, WA, etc.) | All parties must consent | Explicit spoken "yes" or DTMF confirmation required; implicit "continuing = consent" is legally contested. |
| EU — GDPR | Processing requires a lawful basis; often "consent" or "legitimate interest" depending on purpose | Notice must be explicit, purpose-limited, and retention-limited. ROPA entry required. |
| Healthcare — HIPAA | Any audio containing PHI is PHI | BAA with recorder; encryption at rest; access logs; retention policy. |
| Payment — PCI DSS | Card data over voice | Pause recording during card capture, resume after; evidence of the pause is itself an audit requirement. |

Treat these as **requirements** to be checked off in the design doc, not as suggestions. "Legal approved" is a review gate.

### 2.12 Common UX patterns

- **Keypad menu over STT fallback.** If three rounds of speech recognition fail, say "or press 1 for sales, press 2 for support." Lets the user bail into a reliable UI.
- **Barge-in-safe DTMF.** DTMF should interrupt TTS and jump the state machine immediately. Treat it as a higher-priority signal than speech.
- **Transfer with announcement.** "I'm transferring you to a specialist — this will take about ten seconds." Callers who hear silence during transfer hang up.
- **Recording pause for sensitive fields.** Before taking a credit card, pause recording explicitly ("For your security, I'm pausing the recording."), take the digits, resume. Add a system log entry at pause-start and pause-stop.

## 3. Validation steps

1. **DTMF round-trip (RFC 4733).** Negotiate `telephone-event/8000` in the SDP; send `1` from a reference client; confirm your agent receives the digit; confirm no spurious STT transcription of a pressed digit.
2. **DTMF round-trip (in-band).** With `telephone-event` dropped from the SDP, send the tone as audio; confirm your detector fires. Compare latency against the RFC-4733 case — in-band is typically 50–200 ms slower because the detector waits for the tone to stabilize.
3. **Blind transfer.** From Twilio, respond to a trigger with `<Dial>+1…</Dial>`; confirm the caller is connected to the new destination and your `action` webhook fires with the outcome.
4. **Attended transfer.** Build a conference-based warm transfer; confirm three states — agent + caller, agent + target (private), caller + target (agent left) — reach correctly and no audio leaks between states.
5. **REFER on SIP.** From an Asterisk/Kamailio dialplan or a pjsip-based agent, send `REFER`; confirm the trunk accepts it (some don't) and that your dialog receives `NOTIFY` with `sipfrag` reporting success.
6. **Recording start/stop API.** Call Twilio's recording API mid-call; confirm the recording resource becomes `in-progress`, then `paused`, then `completed`. Download the recording; inspect it with `ffprobe` to confirm the pause window is silent, not clipped out entirely.
7. **Consent flow.** Play the "this call may be recorded" prompt. Hang up before the prompt finishes; confirm the recording does not retain the aborted call. Then play the full prompt, continue, hang up; confirm the recording retains the full call.
8. **PCI redaction drill.** Say a fake 16-digit number mid-call. Confirm recording pauses on a trigger (DTMF, spoken keyword, state transition) and resumes afterwards. Confirm the pause is logged (the pause itself is an auditable event).
9. **Access control.** Attempt to download a recording with a non-admin API key; confirm `403`. Attempt to download a recording that belongs to a different account/tenant; confirm `403`.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| DTMF transport chosen | 10 % | Candidate negotiates RFC 4733 in SDP; in-band is fallback only | Also handles SIP INFO DTMF on legacy trunks |
| DTMF integration | 10 % | Keypad presses reach the agent; state machine handles menus | Demonstrates barge-in interaction (DTMF cancels TTS) |
| Blind transfer | 10 % | Working `<Dial>` or `TransferSIPParticipant`; action webhook on outcome | Fallback on transfer failure (no-answer, busy) back to agent |
| Attended / warm transfer | 10 % | Conference-based or REFER-with-Replaces warm transfer | Private consult leg; context handoff ("the caller is asking about…") |
| Recording trigger | 10 % | Record starts on the right event; stops on hang-up | Pause/resume mid-call for sensitive fields |
| Consent | 15 % | Spoken notice played; evidence of notice captured | Jurisdiction-aware prompt (two-party states get explicit confirmation) |
| Compliance posture | 10 % | Retention + access + encryption spelled out; references HIPAA/PCI/GDPR as applicable | ROPA entry drafted; incident-response path for a recording-leaked scenario |
| Audio quality | 5 % | Transfers and recordings do not clip or drift | P50 mouth-to-ear latency measured for transferred leg |
| Error handling | 10 % | Transfer failure returns caller to agent; recording API failure logged | Automatic retry with backoff; dashboard counters |
| Observability | 5 % | Every DTMF event, transfer, recording start/stop is logged with call SID | Alerts on "recording failed to start" and "transfer success rate < X%" |
| Shutdown | 5 % | Recordings finalize on hang-up; no zero-byte artifacts | Post-call webhook triggers transcription/downstream pipeline |

Below 70 % is a fail-and-redo. The most common sub-70 failure is a transfer feature that works on the sunny path but leaves the caller in limbo when the target doesn't answer.

## 5. Common mistakes

- **Relying on STT to transcribe keypad presses.** STT will transcribe a pressed `3` as "three" sometimes and as nothing other times. Keypad input must come from a dedicated transport (RFC 4733 preferred).
- **Dropping `telephone-event` from the SDP.** You lose RFC 4733 and force in-band or SIP INFO. If exercise-02's SDP mutator dropped it, add it back for any agent that cares about DTMF.
- **Transfer-and-lose.** Blind transfer with no `action` webhook. If the target is busy, the caller is dropped into Twilio's default "sorry" and the agent never knows.
- **Caller-ID spoofing on `<Dial>`.** `callerId` must be a number you own; attempting to spoof will either be rejected or (worse) accepted and get you flagged under STIR/SHAKEN. Don't.
- **Attended transfer without a timeout on the consult leg.** Agent calls the target; target doesn't answer; the consult leg rings forever. Cap it (`timeout="20"`).
- **REFER on a trunk that strips it.** Burns an hour of debugging before someone checks the trunk's SIP interop docs.
- **Implicit consent in a two-party-consent state.** "This call may be recorded" played while the user is on hold is not consent. The user must have the opportunity to hear the notice and continue (or hang up without recording occurring).
- **Recording during PCI capture.** Any PAN (card number) in an unredacted recording turns the recording into cardholder data under PCI DSS. Pause explicitly; log the pause; verify in a drill.
- **Storing recordings in a single bucket with no retention.** Build retention from day one; voice recordings are by far the largest line item in your storage bill and the most legally fraught.
- **No access logs on recording replay.** "Who listened to this call" is a question legal will ask. If you can't answer, you have a compliance finding.
- **Transferring and continuing to record under the original recording.** Transfers create a new leg; your recording should either follow the new leg (with new consent if needed) or stop at the transfer. "Silently kept recording the new party" is a two-party-consent violation in most states.
- **Treating recording state as "on/off" in a single variable.** Real state is a 4-tuple: (recording-attempted, recording-started, recording-paused, recording-stopped-reason). Collapse it and you lose the audit trail.

## 6. References

Primary — standards:

- RFC 3261 — SIP — `https://datatracker.ietf.org/doc/html/rfc3261`
- RFC 3264 — Offer/Answer Model with SDP — `https://datatracker.ietf.org/doc/html/rfc3264`
- RFC 3515 — SIP REFER Method — `https://datatracker.ietf.org/doc/html/rfc3515`
- RFC 3891 — SIP Replaces Header (for attended transfer) — `https://datatracker.ietf.org/doc/html/rfc3891`
- RFC 4488 — Suppression of SIP REFER Method Implicit Subscription — `https://datatracker.ietf.org/doc/html/rfc4488`
- RFC 4733 — RTP Payload for DTMF Digits — `https://datatracker.ietf.org/doc/html/rfc4733`
- RFC 2833 — RTP Payload for DTMF (obsoleted by 4733) — `https://datatracker.ietf.org/doc/html/rfc2833`
- RFC 6086 — SIP INFO Framework — `https://datatracker.ietf.org/doc/html/rfc6086`
- RFC 7865 — Session Recording Protocol (SIPREC) — `https://datatracker.ietf.org/doc/html/rfc7865`
- RFC 7866 — SIPREC Metadata Format — `https://datatracker.ietf.org/doc/html/rfc7866`
- RFC 8866 — SDP — `https://datatracker.ietf.org/doc/html/rfc8866`

Vendor documentation:

- Twilio `<Dial>` — `https://www.twilio.com/docs/voice/twiml/dial`
- Twilio `<Record>` — `https://www.twilio.com/docs/voice/twiml/record`
- Twilio Recording Resource API — `https://www.twilio.com/docs/voice/api/recording`
- Twilio Conference — `https://www.twilio.com/docs/voice/twiml/conference`
- LiveKit SIP transfer — `https://docs.livekit.io/sip/`
- LiveKit Egress — `https://docs.livekit.io/home/egress/overview/`
- Asterisk REFER / Transfer — `https://docs.asterisk.org/Deployment/`

Compliance anchors:

- HIPAA — `https://www.hhs.gov/hipaa/index.html`
- PCI DSS v4 — `https://www.pcisecuritystandards.org/document_library`
- GDPR — `https://gdpr-info.eu/`
- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`
- FCC STIR/SHAKEN — `https://www.fcc.gov/call-authentication`

Source policy note. The US state list for two-party consent is a moving target and this reference is intentionally non-exhaustive. The legal plumbing in §2.11 is a starting point, not legal advice. Verify with counsel before any production deployment. Twilio and LiveKit SDK surfaces update frequently; verify method names, request/response shapes, and configuration keys against the current vendor docs when running the exercise.
