# AI Atlas

Interactive web and desktop platform to learn, experiment with, and audit modern **AI Engineering** — from fundamentals to production architecture, agents, MCP, RAG, infrastructure, and security.

## Core Goals
- **Interactive Learning:** Explore concepts visually with real-time execution traces (thoughts, RAG retrieval, tool/MCP calls, latency, tokens).
- **Multi-Model & Extensible:** Plug in OpenAI, Anthropic, Gemini, or local models (Ollama) through hexagonal Ports & Adapters.
- **Self-Updating Curriculum:** Topics, certifications, conferences, and best practices live as declarative Markdown/YAML validated by schemas and updated via PRs + Evals.
- **Web + Desktop:** One codebase targeting web browsers and lightweight desktop apps (Tauri).

## Architecture Overview
This repository follows a **Modular Monolith + Hexagonal Architecture (Ports & Adapters)** with **Event-Driven Tracing**:

```text
ai-atlas/
├── apps/
│   ├── web/              # Interactive UI (graph explorer, agent trace viewer, playground)
│   └── desktop/          # Tauri wrapper (local Ollama & MCP access)
├── packages/
│   ├── core/             # Domain contracts/ports (ILLMProvider, IAgentEvent, schemas)
│   ├── agents-engine/    # Agent orchestrator, MCP client, RAG pipeline, Event Emitter
│   ├── adapters/         # Model & infra adapters (OpenAI, Gemini, Anthropic, Ollama, pgvector)
│   └── curriculum/       # Declarative topics, certifications, skills & prompts (MD/YAML)
├── docs/                 # ADRs (Architecture Decision Records), guides & specs
└── .github/workflows/    # Schema validation, tests & LLM-as-a-Judge evals
