# Voice & Multimodal Agent Engineer — Job Requirements

> **Cycle:** 2026-12 · **Window:** 2026-09-08 → 2026-12-08 (90 days) · **Sample:** 29 postings (23 in-window, 6 just out-of-window retained for breadth)
>
> Raw normalized postings live in [`.aicg/job-requirements.json`](./.aicg/job-requirements.json). The curriculum-plan delta for this cycle lives in [`.aicg/curriculum-plan-delta.json`](./.aicg/curriculum-plan-delta.json). Both files are regenerated on every research run; this document is the human-readable index.

## Summary

Every requirement theme that cleared the **0.30 frequency threshold** maps cleanly onto an existing authored module (`mod-101` through `mod-112`). The 2026-12 cycle proposes **zero curriculum additions** — the market sample confirms the shape of the curriculum rather than extending it. This is consistent with the 2026-11 finding.

**One watchlist escalation to flag:** `req-10` (multimodal vision in a voice turn) jumped from **0.03** in 2026-11 to **0.14** in 2026-12, driven by ElevenLabs Creative Agents (a new product branch), Red Ventures, and Weya AI. Still below threshold, but the Nov cycle's "consider removing the Multimodal half of the title" flag is **reversed**.

**Material market event (2026-10-29):** Deepgram acquired Daily / Pipecat. Postings now bundle Pipecat language with Deepgram's Voice Agents reference architecture. This does **not** change the requirement structure — Pipecat and LiveKit both still appear by name as the two dominant open-source orchestration frameworks — but future cycles should watch Pipecat-vs-Deepgram-Voice-Agents branding.

Other watchlist items essentially flat: MCP server authorship (0.10 → 0.14), speech-to-speech native (0.16 → 0.17), Indic/Arabic multilingual (0.10 → 0.14), voice-model fine-tuning (0.13 → 0.14). None crossed the 0.30 bar.

## Role positioning (`req-01`, frequency 1.0)

Every posting in the sample is a hands-on specialist IC who builds production realtime voice or multimodal agents end-to-end. The role shows up under multiple titles: *Engineer, Conversational Agents* (ElevenLabs), *Software Engineer – AI Voice Systems* (Red Ventures), *AI Engineer, Realtime Voice Agent Platform* (Aloware), *Voice AI Engineer* (HiringBlaze, Upplabs, BSG), *Agentic Engineer (Voice AI)* (Super), *Lead Voice Infrastructure Engineer* (Stuut, retained — IC band), *Real-Time Voice AI Agent Systems Engineer* (HireNow Staffing), *Product Engineer* (Hamming AI, VoiceOps), *AI Engineer – Voice & Agentic Systems* (Weya AI), *Software Engineer, Voice* (indigo.ai Milan), *AI Experience Engineer (Conversational AI)* (Upgrade), *Backend Software Engineer – Engine Team (Voice Agent)* (Deepgram), *Software Engineer, Agents* (LiveKit), *Senior Software Engineer, Voice Agent* (Decagon), *AI/ML Harness Engineer* (Karumi), *Applied AI Engineer* (Infer), *Senior Programmable Voice Engineer* (Miratech).

- **Curriculum owner:** [`mod-101-voice-agent-position`](./lessons/mod-101-voice-agent-position/README.md)
- **Evidence (selected):** ElevenLabs Engineer Conversational Agents, Deepgram Backend Software Engineer Voice Agent, LiveKit Software Engineer Agents, Decagon Senior Software Engineer Voice Agent, Carbon Technology Senior Voice AI Engineer.

## Audio & speech foundations (`req-02`, frequency 0.26)

Below threshold but structurally load-bearing. Explicit sample-rate / codec / buffer fluency is cited by Stuut ("debug across layers from APIs to packet-level issues"; "SIP, RTP, PSTN connectivity"), Miratech ("SIP, RTP, and WebRTC protocols"), BSG ("audio processing"), ElevenLabs ("Realtime audio or WebRTC experience"). Lower frequency reflects postings that assume the foundation and cite higher-layer behaviour.

- **Curriculum owner:** [`mod-102-speech-pipeline-foundations`](./lessons/mod-102-speech-pipeline-foundations/README.md)
- **Takeaway:** keep the module; frequency is structural rather than aspirational.

## Speech-to-text production engineering (`req-03`, frequency 0.76)

Cited in 22 of 29 postings. Dramatic jump from 0.42 in 2026-11 is a sampling artefact — the 2026-12 sample is more voice-centric (fewer ambient-scribe-only postings). Providers named directly: Deepgram (Deepgram ×2 own-role, Simpplr, Carbon, Weya AI), ElevenLabs (as reasoning / realtime layer across multiple postings), Whisper (indirectly via Upplabs, Carbon). Simpplr explicitly names "Deepgram for real-time ASR and streaming speech recognition" plus "OpenAI, Azure Speech, Google Speech, or similar ASR/TTS."

- **Curriculum owner:** [`mod-103-stt-production-engineering`](./lessons/mod-103-stt-production-engineering/README.md)
- **Watchlist (below threshold):** Multilingual Indic / Arabic / Italian STT surfaced in 4 postings (Weya AI, Jodie AI, indigo.ai, BSG) at 0.14 frequency (up from 0.10). Already covered by FLEURS + SeamlessM4T references in `mod-103`; consider surfacing Italian + Hindi + Arabic failure-mode examples specifically when `mod-103` is next touched.

## Text-to-speech production engineering (`req-04`, frequency 0.76)

Cited in 22 of 29 postings. ElevenLabs (Simpplr, Carbon, Weya AI, ElevenLabs own-role), Cartesia (Carbon), AWS Polly / Azure neural (Simpplr), in-house TTS at ElevenLabs. Same sampling-artefact pattern as req-03 — the 2026-12 sample is TTS-heavier because more voice-AI pure-plays sampled. Simpplr surfaces the multi-provider + TTFB craft explicitly: "ElevenLabs for low-latency, natural TTS and conversational voice."

- **Curriculum owner:** [`mod-104-tts-production-engineering`](./lessons/mod-104-tts-production-engineering/README.md)
- **Note:** voice-cloning consent surfaced in 1 posting this cycle (Simpplr: "PII redaction, call-recording controls"). Covered under `mod-104` + `mod-108` (consent / provenance pairing).

## Real-time speech-to-speech & speech-native models (`req-05`, frequency 0.17)

5 of 29 postings reference speech-to-speech models, OpenAI Realtime, or Gemini Live: Aloware ("improve speech-to-speech and traditional pipelines"), BSG (speech-to-speech), indigo.ai (speech-to-speech), Weya AI ("Speech-to-speech models" in preferred). Deepgram Backend SWE references the voice-agent engine broadly. Essentially flat vs. 2026-11 (0.16).

- **Curriculum owner:** [`mod-105-realtime-speech-to-speech`](./lessons/mod-105-realtime-speech-to-speech/README.md)
- **Watchlist:** pipeline (STT→LLM→TTS) still dominates the sample over end-to-end speech-native. If `req-05` crosses 0.30 next cycle, deepen `mod-105` with a dedicated speech-native-production exercise; not actionable this cycle.

## VAD, turn-taking, and barge-in engineering (`req-06`, frequency 0.48)

Surfaced in 14 of 29 postings (union of VAD and barge-in / turn-taking mentions). ElevenLabs ("Optimize latency, barge-in, and turn-taking within a 200ms budget"). HiringBlaze: "Voice Activity Detection (VAD), turn detection, and interrupt handling." HireNow Staffing: "Optimize ASR, STT, TTS, turn-taking, interruption handling, state transitions." Simpplr: "streaming ASR, TTS, VAD, endpointing, turn-taking, and barge-in." Stuut: "streaming STT, TTS, turn detection, conversational voice agents." Carbon: "Built the full voice stack: STT, LLM reasoning, TTS, VAD, turn-taking." Weya AI: "voice activity detection, barge-in."

- **Curriculum owner:** [`mod-106-vad-turn-taking-barge-in`](./lessons/mod-106-vad-turn-taking-barge-in/README.md)

## Telephony & WebRTC transport engineering (`req-07`, frequency 0.62)

18 of 29 postings mention WebRTC, SIP, Twilio, or a specific media server (LiveKit, Pipecat). Deepgram Staff SE: "telephony (SIP, WebRTC, PBX, CCaaS integration)." Carbon: "SIP/WebRTC and telephony platforms (Twilio) and LiveKit or equivalent." Weya AI: "integrated two or more telephony providers or SIP setups" — Twilio, Plivo, Exotel named. Stuut: "SIP trunking, carrier integrations, call routing" + "WebRTC, realtime media platforms." Miratech: "FreeSWITCH, Kamailio, SIP, RTP, WebRTC." HireNow Staffing: "SIP trunking and telephony infrastructure." Red Ventures: "Twilio Voice, Programmable Voice APIs" + Pipecat/LiveKit. SMA Support: Twilio + call routing. BSG: Asterisk + FreeSWITCH.

- **Curriculum owner:** [`mod-107-telephony-webrtc-transport`](./lessons/mod-107-telephony-webrtc-transport/README.md)

## Voice-channel safety, compliance & provenance (`req-08`, frequency 0.31)

9 of 29 postings surface a safety / compliance expectation: HIPAA (Upplabs — healthcare vertical), TCPA / consent (SMA Support, Upgrade — regulated consumer), BFSI / regulated-financial (HiringBlaze India, HireNow Staffing debt collection, Upgrade consumer-financial), voice-cloning consent (Simpplr). Fewer HIPAA mentions this cycle vs. 2026-11 (1 vs. 4) — the Dec sample has fewer healthcare-vertical employers, not a market shift. EU AI Act and PCI DSS surfaced zero explicit mentions this cycle — same pattern as Nov; `mod-108` covers them for completeness because enterprise RFPs still require them.

- **Curriculum owner:** [`mod-108-safety-compliance-voice`](./lessons/mod-108-safety-compliance-voice/README.md)
- **Cross-track links:** deep MLSec linked out to [`ai-infra-security-learning`](../ai-infra-security-learning/) / [`security-learning`](../security-learning/); deep risk-engineering to [`ai-risk-engineer-learning`](../ai-risk-engineer-learning/); regulator-facing packet composition to [`ai-evaluation-engineer-learning`](../ai-evaluation-engineer-learning/) (level 35, Governance family).

## Real-time latency budget architecture (`req-09`, frequency 0.72)

21 of 29 postings explicitly target a latency budget. ElevenLabs: "Optimize latency, barge-in, and turn-taking within a 200ms budget" (explicit sub-200 ms target). Simpplr: "response latency" as eval metric. HiringBlaze: "Manage MLOps for ultra-low latency responses." HireNow Staffing: "latency optimization expertise" + "performance bottlenecks, reliability issues." Carbon: "ultra-low latency." Super: "ultra-low latency voice agents using LiveKit Agents." Stuut: "realtime media systems where latency, reliability, and observability matter." The sampling-artefact caveat applies — the Dec sample is more latency-explicit than Nov, but the module coverage is unchanged.

- **Curriculum owner:** [`mod-109-latency-budget-architecture`](./lessons/mod-109-latency-budget-architecture/README.md)

## Multimodal input design (`req-10`, frequency 0.14)

**WATCHLIST ESCALATION.** 4 of 29 postings now explicitly mention multimodal vision in a voice-agent turn, up from 1 of 31 in 2026-11 (0.03 → 0.14). Driven by ElevenLabs Full-Stack Engineer – Creative Agents ("multimodal product development" — a new ElevenLabs product branch); Red Ventures ("real-time voice and multimodal conversational AI agents"); Weya AI ("video agent work"); and ElevenLabs Engineer Conversational Agents (voice + dubbing + creative). Still below the 0.30 threshold, so NO addition this cycle — but the Nov cycle's "consider removing the Multimodal half of the role title" flag is **reversed**. If this crosses 0.20 next cycle, propose a `mod-110` exercise on vision-in-a-voice-turn. If 0.30, deepen the module.

- **Curriculum owner:** [`mod-110-multimodal-input-design`](./lessons/mod-110-multimodal-input-design/README.md)
- **Action this cycle:** none (still below threshold); but watchlist status upgraded from "removal candidate" to "escalating signal."

## Voice-agent orchestration frameworks (`req-11`, frequency 0.62)

18 of 29 postings cite a voice-agent orchestration framework. LiveKit (14 postings — HiringBlaze, Super, HireNow Staffing, Simpplr, Carbon, Weya AI, Red Ventures, Aloware, Hamming ×2, Jodie AI, LiveKit own-role, Deepgram SE, Stuut implicit). Pipecat (7 postings — HiringBlaze, Red Ventures, Carbon, Hamming ×2, Deepgram SE, Deepgram Backend). Vapi (7 postings), Retell (5), Vocode (0). Managed platforms cited more than Nov (Vapi + Retell + Bland co-mentioned by Deepgram SE and Carbon as integration surfaces). **Material structural shift:** Deepgram acquired Daily / Pipecat on 2026-10-29. Postings now bundle Pipecat language inside Deepgram Voice Agents descriptions (Deepgram Staff SE: "Voice agents built on Pipecat, LiveKit, Vapi, Retell or OpenAI Realtime"). Does NOT change requirement structure — both frameworks still named.

- **Curriculum owner:** [`mod-111-voice-agent-orchestration`](./lessons/mod-111-voice-agent-orchestration/README.md)
- **Watchlist (below threshold):** MCP server authorship by voice-AI platforms at 0.14 (up from 0.10) — Deepgram Staff SE explicitly names MCP servers as differentiator; ElevenLabs Full-Stack Creative Agents lists MCP as preferred; Aloware lists MCP. If this crosses 0.30 next cycle, author a `mod-111` exercise on authoring voice-platform MCP servers (session lifecycle, tool contracts, realtime vs. async tool surface).

## Voice + multimodal evaluation & observability (`req-12`, frequency 0.72)

Still the highest-frequency theme. 21 of 29 postings cite evals, regression testing, observability, or eval-gated deployment. Hamming ×2 (the voice-agent-QA product company): "voice-agent QA, test creation, scenario management, evaluation results"; "harden pipelines for ingestion, evaluation, and analytics." Simpplr: "Build evaluation frameworks for WER, intent accuracy, response latency, containment, resolution, escalation, CSAT; establish production observability across the full call path: ASR → LLM → tools → TTS." HireNow Staffing: "scalable testing and evaluation frameworks incorporating A/B testing, regression testing, conversation QA, benchmarking, and KPI measurement." Weya AI: "automated scoring of agent conversations, prompt regression testing." Acto: "Design experiments measuring agent performance, correctness, latency, and hallucination rates." VoiceOps: eval-gated conversation analytics. Aloware, HiringBlaze, Red Ventures, Carbon all cite observability or tracing.

- **Curriculum owner:** [`mod-112-voice-multimodal-eval-and-observability`](./lessons/mod-112-voice-multimodal-eval-and-observability/README.md)
- **Cross-track link:** application-layer eval methodology at depth is owned by [`ai-eval-engineer-learning`](../ai-eval-engineer-learning/) (level 30); release-assurance methodology is owned by [`ai-evaluation-engineer-learning`](../ai-evaluation-engineer-learning/) (level 35, Governance family).

## Peer / lower-level requirements (linked out; this track does not teach at depth)

| Req | Theme | Freq | Primary owner | External resources |
|---|---|---|---|---|
| `req-13` | Inference serving depth for audio workloads — streaming batching, KV-cache for long turns, GPU per-stream budget, quantisation | 0.06 | [`ai-infra-inference-engineer`](../ai-infra-inference-engineer-learning/) (level 35) | [vLLM](https://github.com/vllm-project/vllm), [TGI](https://github.com/huggingface/text-generation-inference), [SGLang](https://github.com/sgl-project/sglang), [WhisperX](https://github.com/m-bain/whisperX) |
| `req-14` | Release-assurance methodology / regulator-facing packets for voice | 0.03 | [`ai-evaluation-engineer`](../ai-evaluation-engineer-learning/) (level 35) | [NIST AI RMF 1.0 + GenAI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf), [EU AI Act Regulation 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) |
| `req-15` | Deep ML/AI security at platform scale including audio-domain adversarial defence | 0.03 | [`ai-infra-security`](../ai-infra-security-learning/) / [`security-learning`](../security-learning/) (level 35) | [MITRE ATLAS](https://atlas.mitre.org/), [OWASP LLM Top 10 (2025)](https://owasp.org/www-project-top-10-for-large-language-model-applications/), [NIST AI 100-2 (2025)](https://csrc.nist.gov/publications/detail/nistir/8269/draft) |
| `req-16` | Applied LLM feature engineering craft (prompts, structured outputs, caching, text-LLM streaming, text-level cost/latency SLOs) | 0.71 | [`applied-ai-engineer`](../applied-ai-engineer-learning/) (level 30) | [Chip Huyen — AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/), [Eugene Yan — LLM Patterns](https://eugeneyan.com/writing/llm-patterns/) |
| `req-17` | Deep agent-framework internals (LangGraph, OpenAI Agents SDK, Claude Agent SDK, MCP, tool-calling patterns) | 0.45 | [`agentic-ai-engineer`](../agentic-ai-engineer-learning/) (level 30) | [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents), [MCP spec](https://modelcontextprotocol.io/) |
| `req-18` | Application-layer evaluation methodology (traces, judges, RAG eval, eval-gated CI/CD, online eval) | 0.55 | [`ai-eval-engineer`](../ai-eval-engineer-learning/) (level 30) | [Langfuse](https://langfuse.com/docs), [LangSmith](https://docs.smith.langchain.com/), [Arize Phoenix](https://docs.arize.com/phoenix), [Braintrust](https://www.braintrust.dev/docs), [Weave](https://wandb.ai/site/weave) |
| `req-19` | Fine-tune workflows for voice — ASR domain adaptation, voice-clone fine-tunes, speech-LLM fine-tunes | 0.14 | [`fine-tuning-engineer`](../fine-tuning-engineer-learning/) / [`training-pipeline-engineer`](../training-pipeline-engineer-learning/) (level 30 / 35) | [XTTS](https://arxiv.org/abs/2406.04904), [openai/whisper](https://github.com/openai/whisper) |
| `req-20` | Build leadership, shared-infra authorship, multi-agent architecture, management scope | 0.00 | [`senior-agentic-ai-engineer`](../senior-agentic-ai-engineer-learning/) / [`ai-engineering-manager`](../ai-engineering-manager-learning/) / [`agentic-systems-architect`](../agentic-systems-architect-learning/) (level 40–48) | — (filtered out by strict IC filter) |
| `req-21` | Production Python + TypeScript, async + streaming + WebSocket + WebRTC, FastAPI/Node, tests, CI, Docker, IaC, SQL | 0.90 | [`ai-infra-junior-engineer`](../ai-infra-junior-engineer-learning/) (level 10) | See [`PREREQUISITES.md`](./PREREQUISITES.md) |
| `req-22` | Classical ML + PyTorch + Hugging Face Transformers fluency at applied depth | 0.19 | [`ml-engineer`](../ml-engineer-learning/) (level 20) | See [`PREREQUISITES.md`](./PREREQUISITES.md) |

## Emerging themes below the 0.30 threshold (watchlist, not actionable this cycle)

See [`emerging_themes_below_threshold`](./.aicg/job-requirements.json) in the raw file for the structured list. Summary vs. 2026-11:

- **Multimodal vision in a voice-agent turn** (0.03 → 0.14) — **ESCALATED**. ElevenLabs Creative Agents, Red Ventures, Weya AI. If ≥0.20 next cycle, author a `mod-110` exercise.
- **MCP server authorship by voice-AI platforms** (0.10 → 0.14) — Deepgram Staff SE, ElevenLabs, Aloware. Slight uptick; still below threshold.
- **Multilingual voice — Indic, Arabic, Hinglish, Italian** (0.10 → 0.14) — Weya AI, Jodie AI, indigo.ai, BSG. Already covered by FLEURS + Speechmatics references in `mod-103`; next revision should surface failure-mode examples specifically.
- **Voice-agent QA / regression tooling** (0.03 → 0.07) — Hamming ×2, Karumi ("AI/ML Harness Engineer"), VoiceOps. Covered by `mod-112`.
- **Voice model fine-tuning requested by the voice-agent engineer** (0.13 → 0.14) — Carbon, Infer, Karumi, indigo.ai. The when-to-fine-tune decision stays with this track; training work linked out to [`fine-tuning-engineer`](../fine-tuning-engineer-learning/) / [`training-pipeline-engineer`](../training-pipeline-engineer-learning/).
- **Call-center-grade production scale** (0.06 → 0.07) — Hamming (10K parallel calls, 99.99% uptime), HireNow Staffing (millions of voice interactions), Simpplr (frontline). Covered by `mod-107` / `mod-109`.
- **WhatsApp / omnichannel agent extension** (0.10 → 0.07) — Weya AI. Chat-channel craft owned by [`applied-ai-engineer`](../applied-ai-engineer-learning/); this track owns the voice-channel-specific pieces only.
- **Deepgram ownership of Pipecat (post 2026-10-29 acquisition)** (new tracking item, ~0.24) — Deepgram ×2, Red Ventures, Hamming ×2, HiringBlaze, Carbon. Market-structure note, not a new requirement.

## Salary signal (partial — 18 of 29 postings disclose)

US IC Voice & Multimodal Agent Engineer base (n=12): p25 ≈ $135K, median ≈ $175K, p75 ≈ $230K, p90 ≈ $290K. Upper band stretched vs. 2026-11 ($135K / $170K / $215K / $250K) due to voice-AI pure-plays — LiveKit $135K–$300K, Decagon $250K–$330K, Stuut $250K–$290K, HireNow $200K–$300K. India IC (n=2): ₹20L–₹50L (Infer, HiringBlaze). Milan IC (n=1, indigo.ai): €40K–€70K (materially below the Berlin band observed last cycle). UK/EU senior IC (n=1, Jodie AI): £140K–£180K / €165K–€210K. Canada (n=1, Upgrade): CAD $140K–$180K. Philippines (n=1, SMA): ₱70K/mo.

Full per-posting verbatim ranges in [`salary_summary.ranges_verbatim`](./.aicg/job-requirements.json).

## Ownership rule

Primary coverage is assigned to the lowest-level role where a skill is genuinely required. Higher-level tracks link to the owner unless additional depth, architectural context, or leadership scope is required. See [`.aicg/job-requirements.json#ownership_rule`](./.aicg/job-requirements.json) for the full role-boundary narrative.

## How this file was produced

WebSearch + WebFetch fan-out across 10+ job boards (Greenhouse, Lever, Ashby, Workable, Wellfound, YC Companies, Built In, Himalayas, Workday, direct careers pages) and 60+ employer categories (voice-AI pure-plays, realtime orchestration platforms, telephony providers, frontier labs, applied-voice product cos, contact-centre AI, in-vehicle / smart home). For JS-rendered Ashby pages (Deepgram, Cartesia, LiveKit, Decagon direct careers), this cycle used aggregator mirrors (freehire.me, himalayas.app, zapply.jobs, purpose.jobs) and venture-portfolio mirrors (Madrona, Redpoint, SV Angel, Stage2.Capital) which re-publish verbatim bullets from the same postings. Postings normalized into `.aicg/job-requirements.json`. Frequencies computed across the full 29-posting sample. Excluded-posting ledger (31 URLs including Decagon Staff, Cartesia Voices / Agent Harness, LiveKit Senior Agents / FDE, Deepgram Applied AI, Pallet, Aspenview, Together AI — all JS-rendered pages or Staff/Senior/Lead roles above IC filter) stored in [`.aicg/job-requirements.json#excluded_postings`](./.aicg/job-requirements.json).

See [`.aicg/research/runs/voice-agent-engineer/raw/postings-2026-12.json`](./.aicg/research/runs/voice-agent-engineer/raw/postings-2026-12.json) for the raw subagent output (postings + excluded + search log). The 2026-11 cycle's raw output remains at [`.aicg/research/runs/voice-agent-engineer/raw/postings.json`](./.aicg/research/runs/voice-agent-engineer/raw/postings.json) for diff review.
