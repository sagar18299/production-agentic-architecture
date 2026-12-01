# Production Agentic AI Architecture Rules (`AGENTS.md`)

When building, extending, or auditing an Agentic AI or enterprise RAG application, follow the **12-Layer Production-Grade Agentic AI Application Architecture** invariants below.

For the full step-by-step greenfield build procedure, Mermaid diagrams, canonical repository layout, and ship-readiness checklist, activate the `production-agentic-architecture` skill (`SKILL.md` and its `references/`).

---

## Core Architectural Invariants

1. **12-Layer Separation of Concerns**:
   Keep strict module boundaries across **Users/Channels** (`api/`, `ui/`), **Orchestration** (`agents/`, `workflow/`), **Tools & Integrations** (`tools/`), **Context & Memory** (`cache/`, `retrieval/`, `storage/`), **Guardrails** (`guardrails/`), **LLM Gateway** (`gateway/`), **Observability & Evals** (`logging_config`, `evaluation/`), and **Infrastructure/Delivery** (`infra/`, `.github/`).
2. **LLM Gateway Only (No Vendor Lock-In)**:
   Never call OpenAI, Anthropic, Google, or Bedrock SDKs directly from routes or sub-agents. Route all completions, embeddings, and reranking through an LLM Gateway client using logical aliases (e.g., `agent-reason`, `agent-fast`, `agent-embed`, `agent-rerank`) configured in `litellm_config.yaml` (or equivalent gateway config).
3. **Zero-Trust Multi-Tenancy & RBAC**:
   Every request must authenticate into a verified `TenantContext(tenant_id, user_id, roles)`. Enforce `tenant_id` and `roles` at the **Vector DB**, **Operational DB**, **Cache Key**, and **Tool Registry** boundaries—never rely on LLM prompts for authorization.
4. **Defense-in-Depth Guardrails**:
   - Run **Input Guardrails** (prompt-injection blocking, PII/secret redaction, optional managed guardrail API) before orchestration.
   - Sanitize untrusted retrieved context and tool outputs before passing them to downstream sub-agents.
   - Run **Output Guardrails** (citation verification, grounding score, output PII/secret masking, clean abstention) before returning responses.
5. **Bounded & Sandboxed Agent Execution**:
   - Enforce `max_steps` on all multi-agent loops and timeouts on all tool calls.
   - Every tool must declare `allowed_roles` and `requires_approval` in the `ToolRegistry`.
   - Never run `eval()`, `exec()`, or unrestricted shell commands on LLM output in-process; use an AST-whitelisted evaluator or an isolated external sandbox.
6. **Externalized Versioned Prompts**:
   Store all prompts in versioned files (`prompts/<name>_v1.yaml`) and load them via a `PromptRegistry`. Do not hardcode multi-line system prompts in source code.
7. **Deterministic Offline Mode**:
   Every external integration (LLM Gateway, Vector DB, Cache, Operational DB) must maintain an offline/in-memory fallback so unit tests, integration tests, and evals run with zero API keys or cloud credentials.
8. **Observability & RFC-7807 Errors**:
   Propagate `X-Request-ID` and `tenant_id` in structured JSON logs, record per-step agent traces and token usage, and raise typed domain exceptions mapped to RFC-7807 JSON responses.

---

## Mandatory Verification Before Completing Changes

Always run and pass all local quality gates before finishing any implementation:
- Linting & formatting (e.g., `ruff check`, `ruff format --check`)
- Static type checking (e.g., `mypy src`)
- Unit & integration test suite in offline mode (e.g., `pytest -v`)
- Automated golden-dataset evaluation quality gate
