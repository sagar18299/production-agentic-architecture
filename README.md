# Production-Grade Agentic AI Application Architecture

[![GitHub Stars](https://img.shields.io/github/stars/sagar18299/production-agentic-architecture?style=for-the-badge&logo=github&color=6366f1)](https://github.com/sagar18299/production-agentic-architecture/stargazers)
[![GitHub Release](https://img.shields.io/github/v/release/sagar18299/production-agentic-architecture?style=for-the-badge&color=0ea5e9)](https://github.com/sagar18299/production-agentic-architecture/releases)
[![License: MIT](https://img.shields.io/github/license/sagar18299/production-agentic-architecture?style=for-the-badge&color=10b981)](./LICENSE)

[![Works with Antigravity](https://img.shields.io/badge/Works_With-Antigravity-6366f1?style=flat-square)](https://github.com/sagar18299/production-agentic-architecture)
[![Works with Claude Code](https://img.shields.io/badge/Works_With-Claude_Code-f59e0b?style=flat-square)](https://github.com/sagar18299/production-agentic-architecture)
[![Works with Cursor](https://img.shields.io/badge/Works_With-Cursor-0ea5e9?style=flat-square)](https://github.com/sagar18299/production-agentic-architecture)
[![Works with Codex](https://img.shields.io/badge/Works_With-Codex-10b981?style=flat-square)](https://github.com/sagar18299/production-agentic-architecture)
[![Works with Gemini CLI](https://img.shields.io/badge/Works_With-Gemini_CLI-8b5cf6?style=flat-square)](https://github.com/sagar18299/production-agentic-architecture)
[![Works with GitHub Copilot](https://img.shields.io/badge/Works_With-GitHub_Copilot-ec4899?style=flat-square)](https://github.com/sagar18299/production-agentic-architecture)

A model-agnostic, open-source **Agent Skill + Antigravity Plugin + `AGENTS.md` Rules** package that teaches any LLM coding assistant (**Antigravity, Claude Code, Gemini CLI, Codex, Cursor, Windsurf, GitHub Copilot**) how to design, scaffold, audit, and verify **production-ready, secure, observable, and scalable 12-layer Agentic AI applications**.

```bash
npx skills add sagar18299/production-agentic-architecture
```

> **Live AWS Reference Implementation:** [sagar18299/production-rag-aws](https://github.com/sagar18299/production-rag-aws)

---

## 12-Layer Reference Architecture

![12-Layer Production Agentic AI Architecture](./assets/12-layer-architecture.png)

<details>
<summary>View interactive Mermaid diagram</summary>

```mermaid
flowchart TB
    subgraph L1["1. Users & Channels"]
        U1["Web / Mobile / Desktop UI · Slack / Teams · REST + SSE · /health/*"]
    end

    subgraph L5["5. Defense-in-Depth Guardrails"]
        IG["Input: Schema, Prompt Injection, PII/Secrets, Policy"]
        OG["Output: Tool Sanitization, Citations, PII Masking, Abstention"]
    end

    subgraph L2["2. Orchestration Layer (LangGraph StateGraph)"]
        RH["Request Handling (OIDC/JWT RS256, TenantContext, Rate Limit)"]
        PL["Planner / Reasoner (1..max_steps)"]
        SA["Sub-Agents: Researcher · Analyst · Coder + Memory Manager"]
        AE["Action Executor (Tool Selection, Citations, SSE Stream)"]
        L12["12. Human-in-the-Loop (requires_approval + Feedback)"]
        RH --> PL --> SA --> AE
        AE -.-> L12
    end

    subgraph L3["3. Tools & Integrations"]
        TR["RBAC ToolRegistry · MCP Adapters · AST / Sandbox Exec"]
    end

    subgraph L4["4. Context & Memory"]
        CM["Redis Short-Term · Long-Term Store · Hybrid Vector DB (Dense+BM25+RRF) · KG"]
    end

    subgraph L6["6. LLM Gateway (LiteLLM Proxy)"]
        GW["Logical Aliases · Retries · Circuit Breakers · Failover · Offline Mode"]
    end

    subgraph L7["7. Model Layer"]
        MD["Claude · GPT · Gemini · Nova | Llama · Mistral · Qwen"]
    end

    subgraph L8_11["Foundation, Governance & Delivery (Layers 8–11)"]
        L8["8. Observability & Evals (JSON Logs, X-Request-ID, Traces, RAGAS/CI Gates)"]
        L9["9. Security & Governance (Multi-Tenant RBAC, Keyless IAM, VPC/WAF, GDPR)"]
        L10["10. Infrastructure (Modular Terraform IaC, Private VPC, Containers)"]
        L11["11. DevOps & CI/CD (Ruff, Mypy, Zero-Key Offline Pytest, OIDC CD)"]
    end

    L1 --> IG --> RH
    AE --> OG --> L1
    SA <--> L3
    SA <--> L4
    PL <--> L6 <--> L7
    L2 -.-> L8_11
    L6 -.-> L8_11
```

</details>

---

## See It in Action

![Demo: Auditing and fixing a RAG repo with production-agentic-architecture](./assets/demo.gif)

---

## Default AI Agent vs. With This Skill

| Capability | Default AI Coding Agent | With `production-agentic-architecture` |
| :--- | :--- | :--- |
| **LLM Integration** | Hardcodes `openai` / `anthropic` SDK calls directly in routes | Routes via **LiteLLM Gateway** logical aliases (`agent-reason`, `agent-fast`) with circuit breakers & failover |
| **Multi-Tenancy & RBAC** | Relies on prompt hints or omits `tenant_id` filters in vector DBs | Enforces verified `TenantContext(tenant_id, user_id, roles)` at every DB, cache, vector, and tool boundary |
| **Guardrails** | Happy-path prompting with raw user/tool strings | **Defense-in-depth**: input injection/PII redaction, tool output sanitization, output citation checks & clean abstention |
| **Tool & Code Safety** | Exposes raw DB clients or `eval()` / `exec()` to the LLM | RBAC-gated `ToolRegistry` (`allowed_roles`, timeouts, `ToolCallRecord`) + strict **AST whitelist / isolated sandbox** |
| **Orchestration & Memory** | Single monolithic prompt loop with unbounded retries | Bounded **LangGraph** `Planner` → `Researcher / Analyst / Coder`, `max_steps`, Redis + Hybrid RAG (Dense + BM25 + RRF) |
| **Offline Dev & CI** | Tests break or get skipped without live API keys | Mandatory **`LLM_GATEWAY_MODE=offline`** + `:memory:` stores so `pytest` and CI eval gates run with zero secrets |
| **Prompts & Observability** | Prompts hardcoded in `.py` files; `print()` debugging | Versioned `prompts/*_v1.yaml` files, `X-Request-ID` correlation, structured JSON traces, token/cost tracking & RAGAS gates |
| **Infra & Approvals** | Ad-hoc scripts and unchecked destructive tool calls | Modular **Terraform IaC**, keyless OIDC CI/CD, and optional **Layer 12 `requires_approval`** human checkpoints |

---

## What's Inside

```text
production-agentic-architecture/
├── .claude-plugin/
│   ├── marketplace.json              # Claude Code plugin marketplace catalog
│   └── plugin.json                   # Claude Code plugin manifest
├── assets/
│   ├── 12-layer-architecture.png     # Visual 12-layer reference diagram
│   ├── demo.gif                      # 30-second audit & fix CLI walkthrough
│   └── social-preview.png            # 1280x640 repository banner
├── plugin.json                       # Antigravity plugin manifest
├── rules/
│   └── AGENTS.md                     # Always-on architectural invariants
└── skills/
    └── production-agentic-architecture/
        ├── SKILL.md                  # Step-by-step greenfield build procedure & invariants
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

### Option 2: Claude Code Native Plugin Marketplace

```bash
/plugin marketplace add sagar18299/production-agentic-architecture
/plugin install production-agentic-architecture@production-agentic-architecture-marketplace
```

### Option 3: Antigravity Plugin (Installs Skill + Always-On Rules as One Toggleable Bundle)

```bash
git clone https://github.com/sagar18299/production-agentic-architecture.git \
  ~/.gemini/config/plugins/production-agentic-architecture
```

### Option 4: Per-Repository Setup (Any LLM / IDE)

Copy `skills/production-agentic-architecture/` into `.agents/skills/` and `rules/AGENTS.md` to the root of your project repository (GitHub Copilot and Codex also read `AGENTS.md` automatically).

---

## Example Prompts to Try

- *"Using the `production-agentic-architecture` skill, design and scaffold a new multi-tenant Agentic AI support platform with FastAPI, LangGraph, LiteLLM, and Qdrant."*
- *"Add a Planner + Researcher/Analyst/Coder multi-agent orchestrator and RBAC ToolRegistry following the 12-layer blueprint."*
- *"Audit this repository against `production-rules-checklist.md` and list all security, multi-tenancy, and observability gaps."*

---

## License

MIT © [Sagar Sharma](https://github.com/sagar18299)
