# exercise-03 — Walk a Vocode Pipeline as the Minimal Compare Point — Reference Solution

## 1. Solution overview

Vocode is an open-source Python library (`vocode-python`, maintained at `vocode-dev/vocode-python`) for building realtime voice agents. It predates Pipecat and LiveKit Agents and is intentionally **smaller in surface area**: there is one central conversation class (`StreamingConversation`), a transcriber interface, an agent interface (chat with an LLM), and a synthesizer interface. There is no pipeline DSL and no plugin registry — you wire the components by hand.

This exercise is a **compare-point walkthrough**, not a production shipment. The deliverable is:

1. A minimal working Vocode agent that captures microphone, transcribes, calls an LLM, and speaks the reply.
2. A side-by-side map of Vocode's primitives against Pipecat (exercise-01) and LiveKit Agents (exercise-02).
3. A short "when Vocode is the right tool" and "when it isn't" section.
4. A rubric for grading either a walkthrough document or a working local-audio demo.

The grading rubric rewards clarity of the mapping and honest trade-offs, not feature parity with the larger frameworks.

<!-- verify-at-runtime: Vocode's API has evolved; the hosted "Vocode Cloud" product and the open-source `vocode-python` library are distinct. Class names below (StreamingConversation, DeepgramTranscriber, ChatGPTAgent, AzureSynthesizer) match the open-source library at the time of writing; re-check against the repo in §6 before pinning versions. -->

## 2. Implementation

### 2.1 Install and bootstrap

```bash
pip install "vocode" "python-dotenv"
# Platform extras for audio:
#  - macOS/Linux: pyaudio via `brew install portaudio` / `apt-get install portaudio19-dev`
```

Environment variables:

```bash
OPENAI_API_KEY=...
DEEPGRAM_API_KEY=...
AZURE_SPEECH_KEY=...
AZURE_SPEECH_REGION=...
```

### 2.2 Minimal local-audio agent

```python
# vocode_agent.py
import asyncio
import logging
import signal

from dotenv import load_dotenv
from vocode.helpers import create_streaming_microphone_input_and_speaker_output
from vocode.streaming.agent.chat_gpt_agent import ChatGPTAgent
from vocode.streaming.models.agent import ChatGPTAgentConfig
from vocode.streaming.models.message import BaseMessage
from vocode.streaming.models.synthesizer import AzureSynthesizerConfig
from vocode.streaming.models.transcriber import DeepgramTranscriberConfig, PunctuationEndpointingConfig
from vocode.streaming.streaming_conversation import StreamingConversation
from vocode.streaming.synthesizer.azure_synthesizer import AzureSynthesizer
from vocode.streaming.transcriber.deepgram_transcriber import DeepgramTranscriber

load_dotenv()
log = logging.getLogger("vocode-agent")


async def main() -> None:
    microphone_input, speaker_output = create_streaming_microphone_input_and_speaker_output(
        use_default_devices=True,
    )

    conversation = StreamingConversation(
        output_device=speaker_output,
        transcriber=DeepgramTranscriber(
            DeepgramTranscriberConfig.from_input_device(
                microphone_input,
                endpointing_config=PunctuationEndpointingConfig(),
            )
        ),
        agent=ChatGPTAgent(
            ChatGPTAgentConfig(
                initial_message=BaseMessage(text="Hi — how can I help?"),
                prompt_preamble=(
                    "You are a concise voice assistant. "
                    "Reply in one or two short sentences. "
                    "Do not use markdown, emoji, or bulleted lists."
                ),
                model_name="gpt-4o-mini",
            )
        ),
        synthesizer=AzureSynthesizer(
            AzureSynthesizerConfig.from_output_device(speaker_output)
        ),
    )

    await conversation.start()
    print("Conversation started — speak into the mic. Ctrl+C to quit.")
    signal.signal(signal.SIGINT, lambda _s, _f: asyncio.ensure_future(conversation.terminate()))
    while conversation.is_active():
        await asyncio.sleep(0.1)


if __name__ == "__main__":
    asyncio.run(main())
```

### 2.3 The anatomy of a Vocode conversation

```
┌──────────────┐     bytes     ┌─────────────┐    text     ┌──────────┐
│ InputDevice  │──────────────▶│ Transcriber │────────────▶│   Agent  │
│ (mic/phone)  │               │             │             │ (LLM)    │
└──────────────┘               └─────────────┘             └──────────┘
                                                                 │
                                                                 ▼
┌──────────────┐     bytes     ┌─────────────┐    text     ┌──────────┐
│ OutputDevice │◀──────────────│ Synthesizer │◀────────────│  Agent   │
│ (speaker)    │               │   (TTS)     │             │  tokens  │
└──────────────┘               └─────────────┘             └──────────┘
```

`StreamingConversation` owns the glue:

- Starts the transcriber and routes final transcripts to the agent.
- Streams agent text to the synthesizer.
- Streams synthesized audio to the output device.
- Fires interrupt/stop events when the transcriber signals a new user utterance mid-reply.

Everything is interface-first: `BaseTranscriber`, `BaseAgent`, `BaseSynthesizer`, `BaseInputDevice`, `BaseOutputDevice`. There is no plugin registry; you either import a built-in subclass or write your own.

### 2.4 Endpointing and interruptions

Vocode's endpointing is driven by the transcriber. `DeepgramTranscriberConfig` accepts an `endpointing_config`:

- `PunctuationEndpointingConfig` — fire a final when the transcriber emits a sentence boundary.
- `TimeEndpointingConfig(time_cutoff_seconds=...)` — fire a final after N seconds of silence.

Vocode does run a VAD-like silence detector, but the semantic turn detection landscape is simpler than LiveKit's — expect more false endpointing on natural pauses.

Interruptions: Vocode's `StreamingConversation` supports interrupts by monitoring the transcriber for new utterances while the synthesizer is active. When detected, it cancels the agent generator and the synthesizer, matching the Pipecat/LiveKit model. The exact tuning (minimum speech duration, noise floor) is simpler than LiveKit's noise-cancellation plugin and may need wrapping in production.

### 2.5 Telephony and server mode

Vocode also ships server mode for inbound/outbound telephony (Twilio, Vonage) via WebSocket adapters:

- `TwilioPhoneConversationWebSocketHandler` for Twilio Media Streams.
- `VonagePhoneConversationWebSocketHandler` for Vonage NCCO / websocket.
- A `TelephonyServer` application that mounts the handlers under FastAPI.

This parallels LiveKit SIP and Pipecat's Daily/Twilio transports but is implemented at the application layer rather than through a mediatransport abstraction.

### 2.6 Mapping Vocode ↔ Pipecat ↔ LiveKit Agents

| Concern | Vocode | Pipecat | LiveKit Agents |
|---|---|---|---|
| Composition primitive | `StreamingConversation(**components)` | `Pipeline([FrameProcessor, ...])` | `AgentSession(**components)` + `Agent` subclass |
| STT | `BaseTranscriber` implementations | `STTService` FrameProcessor | `stt.STT` plugin |
| LLM / agent | `BaseAgent` implementations (`ChatGPTAgent`, custom) | `LLMService` FrameProcessor | `llm.LLM` plugin + `Agent` subclass for tools/instructions |
| TTS | `BaseSynthesizer` implementations | `TTSService` FrameProcessor | `tts.TTS` plugin |
| VAD / endpointing | Transcriber `endpointing_config` | `SileroVADAnalyzer` on transport | `silero.VAD` + optional semantic `MultilingualModel` turn detector |
| Transport | `BaseInputDevice`/`BaseOutputDevice` + per-telephony WS handlers | `transport.input()/.output()` (Daily, local, WebRTC, Twilio, SIP) | LiveKit room (WebRTC) + SIP bridge |
| Streaming interrupts | Built into `StreamingConversation` | `allow_interruptions=True` on `PipelineTask` | Built into `AgentSession`, tunable |
| Tool calls | Agent-level function calls (OpenAI/Anthropic native) | LLM service `function_call` frames | `@function_tool` on `Agent` subclass |
| Observability | DIY logging | `MetricsFrame` with `enable_metrics=True` | Session events + metrics hooks |
| Scaling model | Per-process; run many replicas behind an LB | Same (Pipecat Cloud optional) | Worker dispatch via LiveKit server |

### 2.7 When Vocode is the right tool

- **Fastest "hello world."** Fewer moving parts than Pipecat or LiveKit for a desktop demo.
- **Small code footprint.** No plugin registry; easier to read end-to-end for teaching.
- **Agent-centric extension points.** Writing a custom `BaseAgent` (e.g., a rules engine, a graph-based agent, a RAG agent) is straightforward because the interface is narrow.
- **Twilio-first telephony.** Twilio Media Streams integration is lightweight and well-documented.

### 2.8 When Vocode is not the right tool

- **Composed pipelines with middleware.** Pipecat's `FrameProcessor` chain is cleaner for inserting moderation, logging, or custom processors between stages.
- **WebRTC-native products.** LiveKit Agents is purpose-built around a WebRTC SFU; Vocode uses WebSockets and relies on Twilio/Vonage for telephony.
- **Horizontal scaling with job dispatch.** LiveKit's worker-dispatch model is more operational; Vocode needs an application-level scheduler.
- **Turn-detection fidelity.** LiveKit's semantic turn detector reduces false endpoints on natural speech; Vocode relies on simpler heuristics.
- **Built-in metrics.** Pipecat emits per-stage TTFB frames out of the box.

### 2.9 Threat and governance alignment

Vocode's narrower surface area actually simplifies governance mapping:

- **OWASP ML Top 10 — ML01:2023 Input Manipulation Attack.** Subclass `BaseAgent` to insert a moderation call before returning tokens; there is no plugin boundary to hide the step behind.
- **MITRE ATLAS — AML.T0051 LLM Prompt Injection.** Guardrails live in `prompt_preamble` (visible, versionable) and in the agent subclass code; easier to audit than frameworks with implicit prompt mutation.
- **NIST AI RMF — Govern 1.6 (documentation).** With fewer abstractions, documenting "what the agent does" is less about tracing framework internals and more about reading the `BaseAgent` subclass.

The trade-off is the inverse: fewer built-in safety hooks. Rate-limiting, redaction, and authorization are entirely your job.

## 3. Validation steps

1. **Install + device check.** `pyaudio` opens the default mic and speaker without errors.
2. **Local smoke test.** Run `vocode_agent.py`; speak a short phrase; hear a reply.
3. **Three-turn context test.** Verify `ChatGPTAgent` maintains chat history across turns ("my name is Mira" → "what's 2+2" → "what did I say my name was?" returns "Mira").
4. **Interruption test.** Prompt a long reply; speak over it. Agent stops; next transcription triggers a fresh turn.
5. **Comparative walkthrough deliverable.** Produce a 1-page document (markdown) that answers:
   - What's the Vocode equivalent of a Pipecat `FrameProcessor`?
   - What's the Vocode equivalent of a LiveKit `Agent` subclass?
   - For your product (describe in one line), which framework would you pick and why?
   - Which three Vocode features are missing compared to the larger frameworks?
6. **Telephony extension (optional stretch).** Wire `TelephonyServer` with the Twilio handler and place a test call.
7. **Governance review.** Add a moderation call into a custom `BaseAgent` subclass; show that hostile inputs are blocked before the LLM sees them.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Working local agent | 20 % | Three-turn conversation in local audio | Twilio telephony extension |
| Correct component mapping | 20 % | Vocode primitives placed opposite Pipecat / LiveKit equivalents | Covers tool-call and observability axes |
| Endpointing explanation | 10 % | `PunctuationEndpointingConfig` vs `TimeEndpointingConfig` compared | Honest discussion of natural-pause false positives |
| Interruption walkthrough | 10 % | Describes how `StreamingConversation` cancels the agent + synthesizer | Shows code path or event sequence |
| "When to choose" analysis | 10 % | Honest trade-offs, not a feature-parity checklist | Grounded in a stated product constraint |
| Voice-first prompt | 5 % | `prompt_preamble` forbids markdown, bullets, long replies | Explicit rules for numbers/URLs |
| Governance | 10 % | Moderation step placed in a `BaseAgent` subclass; OWASP/ATLAS/NIST referenced | Server-side authorization enforced on any tool exposed |
| Observability | 5 % | DIY logging + timing shown | Metrics wired to the same backend used in exercise-01/02 |
| Documentation quality | 10 % | Walkthrough reads cleanly; reader can pick a framework from it | Diagrams match the three frameworks consistently |

Below 70 % is a rewrite. The deadliest failure is treating Vocode as "worse Pipecat" rather than a valid tool for a narrower scope; the second is omitting the comparative map (the whole point of the exercise).

## 5. Common mistakes

- **Treating Vocode as deprecated.** It isn't; it serves a different scope. The exercise is about understanding that scope.
- **Copying Pipecat's `FrameProcessor` mental model.** Vocode has interfaces, not a pipeline DSL. Processor-style middleware is a `BaseAgent` subclass or a transcriber wrapper.
- **Forgetting the output-device TTS plumbing.** `AzureSynthesizerConfig.from_output_device(...)` reads the device's sample rate; mismatched configs produce chipmunk or lagging audio.
- **Using a long `initial_message`.** It's spoken before the user says anything; keep it under one sentence.
- **Confusing `vocode-python` (open source) with Vocode Cloud (hosted).** They share branding but not APIs; this exercise is the OSS library.
- **No interrupt tuning.** The default is usable but twitchy in noisy environments; expect to wrap the transcriber or add a VAD.
- **Twilio without a stable WebSocket URL.** Twilio Media Streams requires a publicly reachable endpoint; ngrok is the typical dev tool.
- **Skipping the comparative map.** That deliverable is half the grade; a working demo alone is not enough.

## 6. References

Primary official sources:

- Vocode documentation — `https://docs.vocode.dev/`
- Vocode GitHub (`vocode-python`) — `https://github.com/vocodedev/vocode-python`
- Twilio Media Streams — `https://www.twilio.com/docs/voice/media-streams`
- Vonage Voice API (telephony compare) — `https://developer.vonage.com/en/voice/overview`
- Deepgram streaming STT — `https://developers.deepgram.com/docs/getting-started-with-live-streaming-audio`
- Azure Cognitive Services Speech SDK — `https://learn.microsoft.com/azure/cognitive-services/speech-service/`
- OpenAI Platform — chat completions — `https://platform.openai.com/docs/guides/text-generation`

Compare-point exercise references:

- exercise-01 — Pipecat pipeline (same scope, larger surface area).
- exercise-02 — LiveKit Agents (same scope, different transport model).

Governance and threat frameworks:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Source-policy note. This walkthrough uses the public Vocode docs and repo as its source of truth. No vendor-specific latency or quality numbers are quoted; the comparative map in §2.6 is structural, not performance-based. Re-verify class names against the Vocode repo before pinning a version.
