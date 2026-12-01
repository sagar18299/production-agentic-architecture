---
name: production-agentic-architecture
description: >-
  Production-grade 12-layer architecture blueprint, engineering rules, and build
  procedure for creating secure, observable, multi-tenant Agentic AI applications.
  Use this skill whenever designing, scaffolding, or evolving an Agentic AI or
  enterprise RAG application from scratch or adding multi-agent orchestration,
  guardrails, LLM gateways, memory, tools/MCP, observability, or IaC.
---

# Production-Grade Agentic AI Application Architecture

Use this skill to design and build **production-ready, secure, observable, and scalable Agentic AI applications** following the standard **12-Layer Reference Architecture**. It is model-agnostic and cloud-adaptable (with AWS + FastAPI + LangGraph + LiteLLM + Qdrant + Redis + DynamoDB as the default reference stack).

## Reference Documents (Load on Demand)

- **Full 12-Layer Technical Blueprint, Diagrams & Contracts**: [12-layer-blueprint.md](./references/12-layer-blueprint.md)
- **Production Rules, Anti-Patterns & Ship-Readiness Checklist**: [production-rules-checklist.md](./references/production-rules-checklist.md)

---

## Non-Negotiable Production Invariants

Every Agentic AI application built with this skill MUST enforce these invariants from day one:

1. **Zero Direct Model Vendor Lock-In**: Application code MUST only call logical model aliases (e.g., `agent-reason`, `agent-fast`, `agent-embed`, `agent-rerank`) through an **LLM Gateway Layer** (LiteLLM Proxy or equivalent) with configured retries, circuit breakers, and cross-region/provider failover.
2. **Mandatory Multi-Tenant & RBAC Isolation**: Every request MUST resolve a verified `TenantContext(tenant_id, user_id, roles)`. Vector retrieval, memory lookups, cache keys, document stores, and tool invocations MUST enforce `tenant_id` and `roles` at the data/tool boundary—never rely on prompt instructions for access control.
3. **Defense-in-Depth Guardrails**:
   - **Input**: Validate request schema, block prompt injections, redact/detect PII & secrets, and run policy checks *before* orchestration.
   - **Tool / Context**: Sanitize untrusted tool outputs before passing them to downstream agents.
   - **Output**: Verify citations/grounding, mask PII/secrets, and abstain cleanly when evidence is insufficient.
4. **Bounded, Observable Multi-Agent Execution**: Orchestration MUST enforce `max_steps`, per-tool timeouts, and RBAC `allowed_roles` per tool. Every request MUST emit a correlation `request_id` plus structured traces of planner steps, sub-agent roles, tool calls, latency, and token usage.
5. **Sandboxed Execution Only**: Never run `eval()`, `exec()`, or unrestricted shell commands on LLM-generated code in-process. Use a strict AST-whitelisted evaluator for math/expressions or an isolated sandbox (container/microVM/Lambda) for arbitrary code.
6. **Zero-Key Offline Dev & CI Mode**: Every external dependency (LLM Gateway, Vector DB, Cache, Operational DB) MUST support an offline/in-memory mode (`LLM_GATEWAY_MODE=offline`, `:memory:`) so the entire API, unit/integration test suite, and evaluation gate run deterministically in CI with zero secrets.
7. **Externalized Versioned Prompts & CI Quality Gates**: Store all system/agent prompts as versioned YAML files (`prompts/*_v1.yaml`), never hardcoded strings. Gate merges on `lint`, `typecheck`, `tests`, security scans, and automated retrieval/agent evaluation thresholds.

---

## Step-by-Step Build Procedure (Greenfield App)

Follow this dependency-ordered sequence when scaffolding a new Agentic AI application:

### Phase 1: Foundation & Contracts (Layers 1, 6, 7, 9)
1. **Scaffold canonical repo layout** (see [12-layer-blueprint.md](./references/12-layer-blueprint.md#canonical-repository-layout)):
   `src/<app>/api/`, `agents/`, `tools/`, `retrieval/`, `memory/` (or `cache/`), `guardrails/`, `gateway/`, `storage/`, `prompts/`, `evaluation/`, `models/`, plus `prompts/`, `infra/`, `evals/`, `tests/`, `.github/workflows/`.
2. **Define typed settings & domain schemas**:
   - `config.py` using Pydantic Settings (`extra="ignore"`, strict prod auth checks).
   - `models/schemas.py` with `TenantContext`, `AgentRequest`, `ExecutionPlan`, `PlanStep`, `ToolCallRecord`, `AgentStepTrace`, `Citation`, `AgentResponse`, `UsageRecord`, `FeedbackRecord`.
3. **Build the LLM Gateway client** (`gateway/llm_client.py`) + gateway config (`litellm_config.yaml`) with logical aliases, circuit breaker, retries, and deterministic `offline` mode.
4. **Build Request Handling & Auth** (`api/deps.py`, `api/main.py`): JWT (Cognito/OIDC RS256) + dev-only API key fallback, RBAC dependencies, sliding-window rate limiter, `X-Request-ID` correlation middleware, and RFC-7807 error responses.

### Phase 2: Context, Memory & Guardrails (Layers 4, 5)
5. **Implement Memory & Vector Store**:
   - Short-term conversation history + tenant/user/role-scoped response caching (`Redis` + in-memory fallback).
   - Long-term user preferences & past-action memory store.
   - Hybrid Vector Store (Dense + Sparse BM25 fused with RRF, Parent-Child chunking, mandatory `tenant_id` & `access_roles` payload filters, zero-downtime alias swaps).
6. **Implement Input & Output Guardrails** (`guardrails/`):
   - Prompt injection detection, PII/secret redaction, optional managed guardrail API (e.g., AWS Bedrock Guardrails).
   - Output PII/secret masking, tool-output sanitization, citation validation, grounding score, and clean abstention.

### Phase 3: Tools & Multi-Agent Orchestrator (Layers 2, 3, 12)
7. **Build RBAC-Gated Tool Registry** (`tools/`):
   - Define `BaseTool` interface (`name`, `description`, `allowed_roles`, `requires_approval`, `execute()`).
   - Implement `ToolRegistry` enforcing RBAC checks, timeouts, and structured `ToolCallRecord` auditing.
   - Add core tools (e.g., `knowledge_search`, `document_catalog`, `python_calculator` AST sandbox, and MCP/API adapters as needed).
8. **Build Multi-Agent Orchestrator** (`agents/`):
   - Implement `PlannerReasoner` (decomposing goals into bounded `ExecutionPlan` steps).
   - Implement specialized sub-agents: **Researcher** (RAG/search), **Analyst** (comparison/metrics/synthesis), **Coder** (code/config generation & verification).
   - Implement `ActionExecutor` (tool selection/execution, response builder, output formatter, SSE streaming).
   - Wire into a stateful graph (LangGraph `StateGraph`) with `max_steps`, `MemoryManager`, and optional Human-in-the-Loop (`requires_approval` → `pending_approval`) checkpointing.
   - Externalize all agent prompts into `prompts/*_v1.yaml`.

### Phase 4: Observability, Channels, Infra & Delivery (Layers 1, 8, 10, 11)
9. **Expose API & UI Channels**:
   - REST (`POST /v1/agent/run`, `GET /v1/agent/tools`), SSE streaming (`POST /v1/agent/stream`), feedback (`POST /v1/feedback`), and health probes (`/health/live`, `/health/ready`).
   - Interactive UI (Streamlit/React) showing live execution plans, sub-agent step traces, tool calls, citations, and latency/token telemetry.
10. **Add Observability, Evals, IaC & CI/CD**:
    - Persist per-request token usage & feedback; emit structured JSON logs with `request_id` and `tenant_id`.
    - Add golden-dataset offline evals (`HitRate@K`, `MRR@K`, `Faithfulness`, agent trajectory checks).
    - Provision cloud infra with Terraform (VPC, private endpoints, WAF, keyless IAM roles, containers, managed stores) and GitHub Actions CI/CD with keyless OIDC deploy.

---

## Verification Gate (Required Before Completion)

Before declaring any build or major change complete, run and verify all checks:
1. **Lint & Format**: `ruff check` and `ruff format --check` pass with 0 errors.
2. **Type Safety**: `mypy` passes with 0 errors.
3. **Unit & Integration Tests**: `pytest` passes in `offline` mode, covering RBAC isolation, tool permission denials, prompt-injection blocking, PII redaction/masking, multi-agent traces, and SSE streaming.
4. **Evaluation Gate**: Automated eval suite meets configured quality thresholds.
5. **Security Review**: Confirm zero hardcoded secrets, no unsandboxed code execution, and strict tenant/role filtering on every data path.
