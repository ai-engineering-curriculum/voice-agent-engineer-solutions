# exercise-04 — Managed Platforms Tour — Retell, Vapi, Bland — Reference Solution

## 1. Solution overview

Retell AI, Vapi, and Bland AI are three managed "voice agent as a service" platforms. Each hides the Pipecat/LiveKit/Vocode-style pipeline behind a REST/WebSocket API: you configure an agent (prompt, voice, tools), the platform runs the realtime loop, and you route PSTN/SIP/WebRTC into it.

This exercise is a **tour**, not a build. The deliverable is:

1. A one-page capability map comparing the three platforms across the axes that actually matter for a production voice agent (transports, LLMs, voices, tool calls, interrupts, observability, data residency, telephony).
2. A concrete "quick-start" script against **each** platform's documented REST surface to confirm you can create an agent, place a call, and collect a transcript (or a worked-example pseudo-script if API credentials are not available).
3. A decision rubric — given a product shape, which platform fits and why.
4. An explicit discussion of the governance trade-offs when the pipeline is a vendor.

The grading rubric rewards accurate, source-backed comparisons and honest handling of where the platforms differ. **Any specific pricing or SLA number must be marked `<!-- needs-research -->`**; those numbers change often and must not be invented.

<!-- verify-at-runtime: Managed voice platforms iterate quickly (new models, new voices, new transport features). API shapes shown below are consistent with the vendor docs at the time of writing; re-verify against the vendor docs in §6 before building. -->

## 2. Implementation

### 2.1 Platform one-liners

- **Retell AI** (`retellai.com`) — Hosted voice-agent runtime. Agents are configured by LLM/voice/tool and attached to a phone number via Retell's telephony or a BYO SIP trunk. The Retell SDK exposes a browser WebRTC client; server-side tools are called via webhooks.
- **Vapi** (`vapi.ai`) — Developer-first voice-agent API. Agents (called "assistants") are composed from "providers" for STT, LLM, TTS, and voice; calls are placed through Vapi's phone infrastructure or forwarded via Twilio/other SIP.
- **Bland AI** (`bland.ai`) — Outbound-first voice calling API. Primary surface is a `POST /v1/calls` endpoint: you pass a pathway/script, a phone number, and it places the call. Pathways are node-graph conversation designs.

### 2.2 Capability comparison

The columns below are axes that a voice-agent team actually cares about. Fill cell contents by reading the vendor docs cited in §6 — do not infer.

| Axis | Retell AI | Vapi | Bland AI |
|---|---|---|---|
| **Primary pattern** | Hosted agent + BYO LLM provider + telephony | Modular "assistant" composed of provider blocks | Outbound-first pathway/script execution |
| **LLM selection** | Choose per-agent (OpenAI, Anthropic, Google, custom endpoint) | Choose per-provider block (OpenAI, Anthropic, Groq, Together, custom) | Managed internal LLM (per Bland docs; model exposure limited) |
| **STT providers** | Managed (Deepgram, others per docs) | Pluggable (Deepgram, AssemblyAI, Azure, Google, etc.) | Managed |
| **TTS / voices** | Multiple built-in (ElevenLabs, PlayHT, OpenAI, Cartesia per docs); voice cloning in enterprise tiers | Pluggable (ElevenLabs, PlayHT, OpenAI, Cartesia, Deepgram Aura, Azure) | Managed; voice list in docs |
| **Interrupt behavior** | Built-in barge-in | Built-in; tunable | Built-in; pathway-aware |
| **Tool / function calls** | Webhook-based (agent emits function call → platform hits your URL) | Native function/tool calling via assistant config | Webhook steps + API-driven variables inside pathways |
| **Transport** | PSTN via Retell's infra, SIP trunk BYO, WebRTC client SDK | PSTN via Vapi infra or Twilio, WebRTC client SDK | PSTN outbound; inbound supported; limited WebRTC |
| **Transcripts / recordings** | Yes (fetched via API or webhook) | Yes (fetched via API; recordings configurable) | Yes (transcript + recording per call) |
| **Observability hooks** | Webhook events (call-started, call-ended, function-call, transcript) | Webhook events + server URL for realtime events | Webhook events + analytics dashboard |
| **Multilingual** | Multiple languages via STT/TTS selection | Multiple languages via provider selection | Multiple languages per docs |
| **Data residency / enterprise** | Enterprise plan options per docs | Enterprise plan options per docs | Enterprise plan options per docs |
| **Pricing model** | Usage-based per-minute, with voice/platform, LLM, TTS, and telephony billed as separate line items; enterprise custom ([retellai.com/pricing](https://www.retellai.com/pricing)) | Usage-based per-minute with provider-cost pass-through (STT/LLM/TTS) plus a platform fee; optional subscription tiers add concurrency/support ([vapi.ai/pricing](https://vapi.ai/pricing)) | Usage-based per-minute bundling LLM/STT/TTS as "talk time", separate transfer-minute rate, optional tiered plans, telephony pass-through ([bland.ai/pricing](https://www.bland.ai/pricing)) |

Rule: whenever a claim is specific (exact model name, exact latency, pricing tier), re-verify it against the vendor doc and update this table. Do not merge with `<!-- needs-research -->` blocks unresolved.

### 2.3 Quick-start A: Retell AI

Retell's canonical outbound path is: create an agent config, create a phone number (or BYO), place a call.

```bash
# 1. Create an LLM (prompt + tools) resource.
curl -X POST https://api.retellai.com/create-retell-llm \
  -H "Authorization: Bearer $RETELL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o-mini",
    "general_prompt": "You are a concise voice assistant. Reply in one or two short sentences. No markdown.",
    "begin_message": "Hi, how can I help?"
  }'
# -> { "llm_id": "llm_abc..." }

# 2. Create an agent that binds the LLM to a voice and transport params.
curl -X POST https://api.retellai.com/create-agent \
  -H "Authorization: Bearer $RETELL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "response_engine": { "type": "retell-llm", "llm_id": "llm_abc..." },
    "voice_id": "11labs-Adrian",
    "language": "en-US",
    "agent_name": "demo-outbound"
  }'
# -> { "agent_id": "agent_xyz..." }

# 3. Place an outbound call (BYO Twilio number or Retell-managed).
curl -X POST https://api.retellai.com/v2/create-phone-call \
  -H "Authorization: Bearer $RETELL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "from_number": "+15550001234",
    "to_number":   "+15559997777",
    "override_agent_id": "agent_xyz..."
  }'
```

For inbound, bind the agent to a Retell-provisioned or BYO phone number. For WebRTC tests, use Retell's Web SDK to start a call from the browser without PSTN.

### 2.4 Quick-start B: Vapi

Vapi's canonical path is: create an assistant, place/receive calls.

```bash
# 1. Create an assistant.
curl -X POST https://api.vapi.ai/assistant \
  -H "Authorization: Bearer $VAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "demo-assistant",
    "firstMessage": "Hi, how can I help?",
    "model": {
      "provider": "openai",
      "model": "gpt-4o-mini",
      "messages": [
        { "role": "system",
          "content": "You are a concise voice assistant. Reply in one or two short sentences. No markdown." }
      ]
    },
    "voice": { "provider": "11labs", "voiceId": "Adrian" },
    "transcriber": { "provider": "deepgram", "model": "nova-3", "language": "en" }
  }'
# -> { "id": "asst_..." }

# 2. Create an outbound call.
curl -X POST https://api.vapi.ai/call/phone \
  -H "Authorization: Bearer $VAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "assistantId": "asst_...",
    "customer": { "number": "+15559997777" },
    "phoneNumberId": "pn_..."
  }'
```

Server-side tools are declared in the `model.tools` array of the assistant config; the Vapi server calls your webhook with a `function-call` payload and expects a JSON result back within a short window.

### 2.5 Quick-start C: Bland AI

Bland's canonical path is a single `POST /v1/calls` with the pathway or free-form task:

```bash
# Free-form task
curl -X POST https://api.bland.ai/v1/calls \
  -H "Authorization: $BLAND_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "phone_number": "+15559997777",
    "task": "You are a concise voice assistant. Call the user, confirm their name, ask when they would like to reschedule.",
    "voice": "mason",
    "reduce_latency": true,
    "record": true
  }'

# Pathway (graph of conversation nodes)
curl -X POST https://api.bland.ai/v1/calls \
  -H "Authorization: $BLAND_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "phone_number": "+15559997777",
    "pathway_id": "pw_abc...",
    "variables": { "customer_name": "Mira" }
  }'
```

Transcripts and recordings are retrieved via `GET /v1/calls/{call_id}`.

### 2.6 When each platform fits

- **Retell AI** fits when your product wants a composable agent with explicit LLM selection and BYO telephony. Enterprise features (SIP trunking, webhooks for every event, concurrency scaling) are first-class. Choose Retell when you are replacing a Pipecat/LiveKit build and need a managed runtime with vendor flexibility.

- **Vapi** fits when you want the maximum provider choice (mix-and-match STT/LLM/TTS) and a developer experience that mirrors the OpenAI Assistants API. Choose Vapi when your differentiator is agent logic or a specific voice/model combo and you don't want to run your own realtime loop.

- **Bland AI** fits when the use case is primarily outbound campaigns driven by pathways/scripts, high call volumes, and lower per-call orchestration complexity. Pathways encode conversation graphs explicitly; LLM creativity is intentionally constrained. Choose Bland when the product is "AI dials and talks to N people with a script."

Anti-patterns (when *not* to pick a managed platform):

- **You need custom DSP** (e.g., music fingerprinting, speaker diarization during the turn, a proprietary wake word). Hosted platforms don't give you the audio path.
- **You need sub-200 ms custom LLM or TTS.** Managed platforms serialize through their infra; self-hosted paths (mod-105 realtime S2S) are faster.
- **You need on-prem / air-gap.** All three are SaaS by default; enterprise private cloud exists but is a different product.
- **You want to own the model-prompt-tool loop for compliance review.** The vendor owns the loop; your prompt is one input.

### 2.7 Decision rubric

Score your product against these axes; the platform with the highest weighted sum wins.

| Axis | Weight | Retell AI | Vapi | Bland AI | Self-host (ex-01/02/03) |
|---|---|---|---|---|---|
| Outbound campaign volume | High | ✓✓ | ✓✓ | ✓✓✓ | ✓ |
| Provider flexibility | High | ✓✓ | ✓✓✓ | ✓ | ✓✓✓ |
| Custom DSP / audio path | High | — | — | — | ✓✓✓ |
| On-prem / air-gap | High | Enterprise only | Enterprise only | Enterprise only | ✓✓✓ |
| Time-to-ship | Medium | ✓✓ | ✓✓✓ | ✓✓✓ | ✓ |
| Observability depth | Medium | ✓✓ | ✓✓ | ✓✓ | ✓✓✓ |
| Compliance / data residency | Medium | Enterprise per docs | Enterprise per docs | Enterprise per docs | ✓✓✓ |

Fill cell values empirically for your product constraints. The point isn't that one platform always wins — it's that you stated the trade-off explicitly before committing.

### 2.8 Governance — using a managed pipeline

When the pipeline is a vendor's, the governance surface changes shape:

- **OWASP ML Top 10 — ML01:2023 Input Manipulation Attack / ML05:2023 Model Theft.** Prompts, tools, and transcripts travel through the vendor. Confirm the vendor's data-use and model-training policies and their enterprise contract terms if your inputs include PII, PHI, or financial data.
- **MITRE ATLAS — AML.T0040 Exfiltrate via Model Inversion, AML.T0060 Reverse-engineer Prompt.** The vendor sees your system prompt; the degree of isolation between tenants matters. Ask for a shared-responsibility model doc.
- **NIST AI RMF — Govern 2.1 (roles & responsibilities), Govern 4.1 (vendor accountability).** The platform is a subprocessor. A responsible deployment includes:
  - A DPA (Data Processing Addendum) with the vendor.
  - A documented list of subprocessors the vendor uses (LLM providers, TTS providers).
  - Logging/retention terms for recordings and transcripts.
  - Incident-response SLAs.
  - Opt-out of training on your data.

The agent you build on a managed platform is still your legal responsibility; the governance work moves from "building the pipeline" to "selecting and contracting the vendor."

## 3. Validation steps

1. **Capability-matrix fill.** For each cell in §2.2, cite the exact page of the vendor doc that supports the claim. No invented capabilities.
2. **Retell quick-start.** Create an LLM, agent, and phone call (test number); confirm the call connects and a transcript is retrievable. If credentials unavailable, document the exact request/response shapes from the vendor docs.
3. **Vapi quick-start.** Same — create an assistant, place a test call, retrieve the transcript.
4. **Bland quick-start.** Same — place a call with a `task` or `pathway_id`, retrieve the transcript.
5. **Interrupt observation.** On each platform, place a test call and interrupt the agent mid-reply. Note the perceived response time to interruption; if a platform offers no knob, record that.
6. **Tool call test.** On Retell and Vapi, define a stub tool that returns a canned JSON; confirm the agent calls it and uses the result.
7. **Decision rubric.** Fill §2.7 for a concrete product shape (write the one-liner); pick a platform; write one paragraph on *why*.
8. **Governance doc.** Produce a one-page shared-responsibility summary for the chosen vendor: data flow, subprocessors, retention, opt-outs, DPA pointer.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Capability matrix accuracy | 20 % | Every non-`needs-research` cell has a doc citation | Includes edge-case axes (multilingual, concurrent calls, WebRTC) |
| Quick-start scripts | 20 % | Working or doc-verified requests for all three platforms | Transcripts retrieved; webhooks observed |
| Decision rubric | 15 % | Rubric filled for a stated product shape with a defensible pick | Uses multiple product shapes to show how the pick changes |
| Governance analysis | 15 % | OWASP/ATLAS/NIST mapped to vendor shared-responsibility concepts | DPA, subprocessors, training opt-outs, retention documented |
| Interrupt / tool observation | 10 % | Documents observed behaviors per platform | Compares interrupt latency across platforms |
| Anti-pattern discussion | 10 % | Identifies at least three "don't pick managed" cases | Ties each anti-pattern to a mod-105/mod-108/mod-109 exercise |
| Source policy adherence | 10 % | `<!-- needs-research -->` used wherever a specific metric can't be verified | Zero invented pricing/SLA/latency claims |

Below 70 % is a rewrite. The deadliest failure is confidently stating specific capabilities or prices without a doc citation; the second is recommending a managed platform without a shared-responsibility doc.

## 5. Common mistakes

- **Treating "managed" as "no governance work."** It shifts the work; it doesn't remove it.
- **Comparing by voice quality alone.** Voices are swappable on all three via their provider blocks or settings; the differentiators are transport, tools, and ops.
- **Assuming provider parity across tiers.** Enterprise plans unlock features (SIP trunking, PCI, HIPAA, multi-region) that free/dev plans do not; always check the tier the quoted feature lives on.
- **Pinning model IDs that change.** `gpt-4o-mini` today, something else tomorrow. Treat model IDs as config, not code.
- **Ignoring data residency.** For EU users, call audio must stay in region or have a documented transfer mechanism. Check the vendor docs.
- **Skipping the webhook signature check.** All three platforms sign webhook callbacks; unsigned endpoints are an impersonation hazard.
- **No fallback for vendor downtime.** A single-vendor voice agent inherits its vendor's uptime. For critical journeys, document a failover (second vendor, degrade to IVR, callback-queue).
- **Quoting pricing or latency numbers without a citation.** These change often; always re-verify or mark `<!-- needs-research -->`.

## 6. References

Primary vendor documentation:

- Retell AI docs — `https://docs.retellai.com/`
- Retell AI API reference — `https://docs.retellai.com/api-references/`
- Vapi docs — `https://docs.vapi.ai/`
- Vapi API reference — `https://docs.vapi.ai/api-reference/`
- Bland AI docs — `https://docs.bland.ai/`
- Bland AI API reference — `https://docs.bland.ai/api-v1/`

Telephony and transport specs:

- Twilio Media Streams — `https://www.twilio.com/docs/voice/media-streams`
- SIP RFC 3261 — `https://datatracker.ietf.org/doc/html/rfc3261`
- WebRTC — `https://www.w3.org/TR/webrtc/`

Governance and threat frameworks:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`
- Cloud Security Alliance — Shared Responsibility Model guidance — `https://cloudsecurityalliance.org/`

Related exercises:

- exercise-01 — Pipecat (self-host compare point).
- exercise-02 — LiveKit Agents (self-host compare point).
- exercise-03 — Vocode (smaller-scope self-host).
- mod-108 — Safety and compliance (DPA, opt-outs, retention policy depth).
- mod-107 — Telephony and WebRTC transport.

Source-policy note. This document is a comparative tour based on public vendor documentation. Pricing, uptime, and performance numbers are intentionally omitted or marked `<!-- needs-research -->` because they change often. Re-verify every table cell against the cited docs before any commitment.
