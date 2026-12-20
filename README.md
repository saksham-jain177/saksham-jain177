<div align="center">

# Saksham Jain

AI engineer building production agentic systems: multi-agent orchestration, real-time multimodal applications, and local LLM pipelines.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## Professional work

- Real-time multimodal AI teammate that joins live meetings and responds in under a second, with per-meeting retrieval and voice activity gating.
- Multi-tenant agent infrastructure where several models coordinate with access controls between them, over a private network.
- Document pipelines that run fully local, so sensitive data never leaves the machine. Deterministic guardrails around the model, not prompts alone.

## Currently building

**harness-bus.** A local message bus where different LLM harnesses hand each other tasks. Messages are stored, delivered once, and survive restarts. Remote participants join over authenticated HTTPS, and identity comes from the credential, so senders cannot be forged.

## Projects

| Project | What it is |
|---|---|
| [harness-bus](https://github.com/saksham-jain177/harness-bus) | Append-only ledger with per-participant cursors and at-least-once delivery. Honest wake modes: poll, boundary, inject, spawn. |
| [Synthetica](https://github.com/saksham-jain177/synthetica-cognitive-sandbox) | A sandbox where agents compete under scarcity and their behaviour is scored. The environment is deterministic. The agents are not. Forked from MiroFish, simulation layer replaced. |
| [FastAPI LLM Inference](https://github.com/saksham-jain177/fastapi-llm-inference) | Local quantized models behind an API, with routing between models, semantic caching, and metrics on every request. |
| [Agentic Deep Research](https://github.com/saksham-jain177/agentic-deep-research) | Dual-agent research system with citation grounding, evidence tables, and cost controls per run. |

## Focus areas

Agent orchestration and harnesses, model routing and evaluation, retrieval with citation grounding, real-time voice and video, local-first inference.

## Connect

[LinkedIn](https://www.linkedin.com/in/saksham-j-95a206225/) · [Email](mailto:177sakshamjain@gmail.com)
