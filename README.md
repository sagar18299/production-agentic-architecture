# Production-Grade Agentic AI Application Architecture (Agent Skill & Plugin)

A model-agnostic, open-source **Agent Skill + Antigravity Plugin + `AGENTS.md` Rules** package that teaches any LLM coding assistant (**Antigravity, Claude Code, Gemini CLI, Codex, Cursor, Windsurf, GitHub Copilot**) how to design, scaffold, and verify **production-ready, secure, observable, and scalable 12-layer Agentic AI applications**.

> **Live AWS Reference Implementation:** [sagar18299/production-rag-aws](https://github.com/sagar18299/production-rag-aws)

---

## What's Inside

```text
production-agentic-architecture/
├── plugin.json                 # Antigravity plugin manifest
├── rules/
│   └── AGENTS.md               # Always-on architectural invariants
└── skills/
    └── production-agentic-architecture/
        ├── SKILL.md            # Step-by-step greenfield build procedure & invariants
        └── references/
            ├── 12-layer-blueprint.md         # Full 12-layer spec, Mermaid diagrams & data contracts
            └── production-rules-checklist.md # Failure-mode mitigations, anti-patterns & ship checklist
```

### The 12-Layer Architecture Covered

1. **Users & Channels** — Web/Mobile/Desktop UI, Slack/Teams, REST + SSE streaming APIs, health probes
2. **Orchestration Layer (Agent Runtime)** — Request handling (AuthN/AuthZ, rate limits), LangGraph Multi-Agent Orchestrator (`Planner/Reasoner` → `Researcher`, `Analyst`, `Coder`), `MemoryManager`, `ActionExecutor`
3. **Tools & Integrations Layer** — RBAC-gated `ToolRegistry`, MCP-compatible tools, Search/DB/API connectors, AST/sandboxed code execution
4. **Context & Memory Layer** — Short-term conversation history (Redis), Long-term preferences & actions, Hybrid Vector Store (Dense + BM25 + RRF + Parent-Child), optional Knowledge Graph
5. **Guardrails Layer** — Input (prompt injection, PII/secret redaction, managed guardrails), Context/Tool sanitization, Output (citation verification, grounding score, PII masking, clean abstention)
6. **LLM Gateway Layer** — Stateless LiteLLM Proxy with logical aliases, retries, circuit breakers, and cross-region/provider failover
7. **Model Layer** — Proprietary (Claude, GPT, Gemini, Nova) & Open-Source (Llama, Mistral, Qwen) models with zero vendor lock-in
8. **Observability & Evaluation Layer** — Structured JSON logs, `X-Request-ID`, per-step agent/tool traces, token usage & cost tracking, offline CI eval gates & online RAGAS evals
9. **Security & Governance Layer** — Zero-trust multi-tenant RBAC/ABAC, keyless IAM, VPC/WAF, tool permissions, sandboxing, GDPR hard delete + instant cache invalidation
10. **Infrastructure Layer** — Modular IaC (Terraform), private networking, serverless/containerized compute & managed stores
11. **DevOps & Delivery Pipeline** — Automated lint, typecheck, offline tests, dependency/container security scans, eval gates, keyless OIDC CD
12. **Human-in-the-Loop (Optional)** — `requires_approval` checkpoints for high-risk actions + `👍/👎` feedback loops

---

## Installation

### Option 1: Universal CLI (`skills.sh` — Antigravity, Claude Code, Cursor, Codex, Gemini CLI)

```bash
npx skills add sagar18299/production-agentic-architecture
```

### Option 2: Antigravity Plugin (Installs Skill + Always-On Rules as One Toggleable Bundle)

```bash
git clone https://github.com/sagar18299/production-agentic-architecture.git \
  ~/.gemini/config/plugins/production-agentic-architecture
```

### Option 3: Per-Repository Setup (Any LLM / IDE)

Copy `skills/production-agentic-architecture/` into `.agents/skills/` and `rules/AGENTS.md` to the root of your project repository.

---

## Example Prompts to Try

- *"Using the `production-agentic-architecture` skill, design and scaffold a new multi-tenant Agentic AI support platform with FastAPI, LangGraph, LiteLLM, and Qdrant."*
- *"Add a Planner + Researcher/Analyst/Coder multi-agent orchestrator and RBAC ToolRegistry following the 12-layer blueprint."*
- *"Audit this repository against `production-rules-checklist.md` and list all security, multi-tenancy, and observability gaps."*

---

## License

MIT © [Sagar Sharma](https://github.com/sagar18299)
