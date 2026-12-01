# Production Engineering Rules & Ship-Readiness Checklist

Follow these strict rules when building or reviewing any Agentic AI application.

---

## 1. Failure Modes & Mandatory Engineering Mitigations

| Production Failure Mode | Mandatory Engineering Rule |
| :--- | :--- |
| **Cross-Tenant / Cross-Role Data Leaks** | Enforce `tenant_id` and `access_roles` filters inside the Vector DB query, Operational DB query, Tool Registry, and Cache key (`cache:{tenant_id}:v{ver}:{user_id}:{role_sig}:{hash}`). Never rely on LLM prompts for ACLs. |
| **Prompt Injection & Indirect Tool Injection** | Run `InputGuardrail` on user input AND sanitize retrieved chunks / tool outputs before feeding them into downstream sub-agents. |
| **PII & Secret Leakage** | Redact PII/secrets on input AND mask PII/secrets on final output. Never log raw secrets, API keys, or unredacted PII in structured logs or traces. |
| **Runaway Agent Loops & Cost Spikes** | Enforce hard `max_steps` (e.g., 4–6), per-tool `asyncio.wait_for` timeouts, sliding-window rate limits, tiered model routing (`fast` for planning/grading, `strong` for synthesis/coding), and per-request token usage logging. |
| **Unsafe Code Execution (RCE)** | Strictly forbid `eval()`, `exec()`, `subprocess`, or dynamic imports on LLM output in-process. Use AST-whitelisted evaluators for math/data expressions or isolated sandboxes (microVM/Lambda/container) for arbitrary code. |
| **Hallucinations & Broken Citations** | Strip out-of-range citation markers, compute grounding scores against retrieved parent chunks, and abstain cleanly when evidence is insufficient. |
| **Model Provider Outages & Throttling** | Route all LLM/Embedding/Rerank calls through an LLM Gateway (LiteLLM) with exponential backoff, circuit breakers, and cross-region/cross-provider fallbacks. Keep embedding fallback on the exact same model/dimension. |
| **Zero-Visibility Debugging** | Propagate `X-Request-ID` via `contextvars` across HTTP middleware, orchestrator steps, tool calls, and usage records. Emit structured `AgentStepTrace` and `ToolCallRecord` objects. |
| **Silent Prompt or Retrieval Regressions** | Externalize prompts into versioned YAML (`prompts/*_v1.yaml`) and enforce automated CI quality gates (`HitRate@K`, `MRR@K`, `Faithfulness`, trajectory tests). |
| **Brittle Local Dev / CI Requiring Paid Keys** | Maintain a deterministic `offline` gateway mode and `:memory:` store fallbacks so `pytest` and evals run in seconds with zero external credentials. |
| **GDPR / Data Lifecycle Non-Compliance** | Support hard delete across Vector Store + Operational DB and atomically bump the tenant cache namespace version (`v{n} -> v{n+1}`) for instant cache invalidation. |

---

## 2. Hard Coding & Architectural Anti-Patterns (NEVER DO)

- **NEVER** instantiate `OpenAI()`, `Anthropic()`, or `boto3.client("bedrock-runtime")` directly inside route handlers or sub-agents — always go through `LLMGatewayClient` using logical model aliases.
- **NEVER** hardcode multi-paragraph system prompts inline in Python/TypeScript files — store them in `prompts/<name>_v1.yaml` and load via `PromptRegistry`.
- **NEVER** allow dev API keys (`dev-admin-key`, etc.) to remain active when `app_env == "prod"` unless explicitly enabled with non-default secrets.
- **NEVER** share cache keys across different tenants, users, or role sets.
- **NEVER** skip RBAC checks inside `ToolRegistry` — tool visibility (`GET /v1/agent/tools`) and tool execution (`ToolRegistry.invoke`) MUST both verify `tenant.roles`.
- **NEVER** let a single failing optional dependency (e.g., Redis cache miss, Bedrock Guardrail transient timeout, Reranker timeout) crash the entire request when a safe degraded fallback exists; fail *closed* on Auth/RBAC/Injection, fail *safe/degraded* on optional performance enhancers.

---

## 3. Ship-Readiness Verification Checklist

Run and verify every item before releasing a new Agentic AI application or major architecture upgrade:

### Code Quality & Static Analysis
- [ ] Linter & formatter pass with zero warnings (`ruff check`, `ruff format --check`).
- [ ] Strict static type checks pass (`mypy src`).
- [ ] Dependency vulnerability audit passes (`pip-audit`).

### Automated Testing (Zero-Key Offline Mode)
- [ ] Unit tests cover: chunking/idempotency, input/output guardrails, AST sandbox rejection of unsafe code, RBAC tool allow/deny, planner decomposition, and circuit breaker state transitions.
- [ ] Integration tests cover: multi-tenant isolation (Tenant A cannot retrieve or list Tenant B's docs), role-level ACL isolation (Engineer cannot access HR-only docs or Admin-only tools), prompt-injection HTTP 400 rejection, `/v1/agent/run` full step trace, and `/v1/agent/stream` SSE event ordering.
- [ ] Existing RAG endpoints (`/v1/query`, `/v1/ingest`, `/v1/feedback`) remain 100% green if evolving an existing system.

### Evaluation & Observability
- [ ] Offline golden-dataset eval passes all configured thresholds (`HitRate@5`, `MRR@5`, `Faithfulness`).
- [ ] Every API response returns `X-Request-ID` and `X-Response-Time-Ms` headers plus token usage & latency metadata.
- [ ] Health probes `/health/live` and `/health/ready` report accurate dependency status.

### Security & Infrastructure
- [ ] No hardcoded API keys, passwords, or AWS credentials anywhere in the repo (`.env` gitignored; `.env.example` contains placeholders only).
- [ ] Terraform validates cleanly (`terraform validate` / `terraform plan`) with keyless IAM Task Roles, encrypted stores, and WAF/private networking.
- [ ] CI/CD pipeline builds, scans containers (Trivy), runs tests + eval gates, and deploys via keyless OIDC.
