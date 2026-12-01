# 12-Layer Production-Grade Agentic AI Architecture Blueprint

This reference defines the complete **12-Layer Architecture** for building production-ready, secure, observable, and scalable Agentic AI applications. Any LLM or engineer can use this document as the architectural source of truth when designing or scaffolding a new system.

---

## High-Level System Architecture

```mermaid
flowchart TB
    subgraph L1["1. Users & Channels"]
        U1["Web / Mobile / Desktop UI"]
        U2["Slack / Teams / Voice / API Clients"]
    end

    subgraph L2["2. Orchestration Layer (Agent Runtime)"]
        RH["Request Handling<br/>(Receiver, Session, AuthN/AuthZ, Rate Limit, Validation)"]
        subgraph AO["Agent Orchestrator"]
            PL["Planner / Reasoner"]
            SR["Sub-Agent: Researcher"]
            SA["Sub-Agent: Analyst"]
            SC["Sub-Agent: Coder"]
            MM["Memory Manager<br/>(Short-term / Long-term)"]
            PL --> SR & SA & SC
            SR <--> SA <--> SC
            SR & SA & SC <--> MM
        end
        AE["Action Executor<br/>(Tool Selection, Execution, Response Builder, Formatter, Stream)"]
        RH <--> AO <--> AE
    end

    subgraph L3["3. Tools & Integrations Layer"]
        T1["Search Engines & Vector DB"]
        T2["SQL / NoSQL Databases"]
        T3["APIs & Enterprise Systems (CRM/ERP/HRMS)"]
        T4["Sandboxed Code Execution"]
        T5["File Storage (S3/GCS/Blob) & Messaging"]
    end

    subgraph L4["4. Context & Memory Layer"]
        M1["Short-Term Memory (Conversation History)"]
        M2["Long-Term Memory (Preferences, Past Actions)"]
        M3["Vector Store (Hybrid Dense + Sparse)"]
        M4["Knowledge Graph (Entities & Relations)"]
    end

    subgraph L5["5. Guardrails Layer (Safety & Control)"]
        IG["Input Guardrails<br/>(Injection, PII/Secrets, Toxicity, Policy, Sanitization)"]
        OG["Output Guardrails<br/>(Harm, Hallucination, PII Masking, Fact Check, Refusal)"]
    end

    subgraph L6["6. LLM Gateway Layer"]
        GW["LiteLLM / Gateway<br/>(Routing, Load Balancing, Failover, Quotas, Cache, Cost, Audit)"]
    end

    subgraph L7["7. Model Layer"]
        MP["Proprietary Models<br/>(Claude, GPT, Gemini, Nova)"]
        MO["Open Source Models<br/>(Llama, Mistral, Qwen)"]
    end

    subgraph L8["8. Observability & Evaluation Layer"]
        OB["Logging | Tracing (Steps/Tools) | Metrics & Cost | Offline/Online Evals | Dashboards & SLOs"]
    end

    subgraph L9["9. Security & Governance Layer"]
        SG["Encryption | Secrets | VPC/WAF | Least Privilege | MCP/Tool RBAC | Sandboxing | GDPR/SOC2/ISO"]
    end

    L1 --> RH
    RH --> IG --> AO
    AO <--> L4
    AE <--> L3
    AO <--> GW
    GW <--> L7
    AE --> OG --> L1
    L2 -.-> L8
    L5 -.-> L8
    L6 -.-> L8
    L2 -.-> L9
    L6 -.-> L9
```

---

## Layer-by-Layer Technical Specification

### Layer 1: Users & Channels
- **Components**: Web App, Mobile/Desktop App, Slack/Teams Bots, API Clients, Voice/IoT, Enterprise Users.
- **Contract**:
  - Expose REST endpoints (`POST /v1/agent/run`, `GET /v1/agent/tools`, `POST /v1/feedback`) and Server-Sent Events (`POST /v1/agent/stream`) for real-time progress (`plan`, `step_start`, `tool_call`, `step_complete`, `token`, `done`).
  - Expose `/health/live` (process liveness) and `/health/ready` (deep dependency checks).

### Layer 2: Orchestration Layer (Agent Runtime)
1. **Request Handling**:
   - *Request Receiver & Validation*: Strict Pydantic schemas with min/max bounds (`max_length`, `max_steps`).
   - *Session Manager*: Stable `session_id` propagation for multi-turn state.
   - *Authentication*: OIDC / Cognito RS256 JWT with cached JWKS in prod; API keys restricted strictly to non-prod unless explicitly opted in.
   - *Authorization*: RBAC / ABAC resolved into `TenantContext(tenant_id, user_id, roles)`.
   - *Rate Limiting*: Per-tenant/per-user sliding window (Redis with in-memory fallback).
2. **Agent Orchestrator** (Stateful Graph — e.g., LangGraph `StateGraph`):
   - *Planner / Reasoner*: Decomposes user goals into a bounded `ExecutionPlan` (`1..max_steps`) with structured JSON output and deterministic fallback.
   - *Sub-Agent: Researcher*: Executes hybrid retrieval (Dense + Sparse + Rerank), document catalog lookups, and external search while preserving source citations.
   - *Sub-Agent: Analyst*: Performs quantitative calculations, comparisons, trend synthesis, and structured trade-off analysis.
   - *Sub-Agent: Coder*: Generates, explains, or validates code/configs/SQL/IaC grounded in internal standards and safe evaluators.
   - *Memory Manager*: Loads/persists short-term conversation turns and long-term user preferences/action summaries.
3. **Action Executor**:
   - *Tool Selection & Execution*: Invokes tools strictly through `ToolRegistry` with RBAC checks, timeouts, and output sanitization.
   - *Response Builder & Output Formatter*: Synthesizes multi-agent outputs into a cohesive, inline-cited (`[1]`, `[2]`) response.
   - *Stream / Return*: Emits structured `AgentResponse` or SSE event stream.

### Layer 3: Tools & Integrations Layer
- **Components**: Search Engines, SQL/NoSQL/Vector DBs, REST/GraphQL APIs, Enterprise Systems (CRM, ERP, HRMS), Code Execution Environment, Object Storage (S3/GCS/Blob), Email/Messaging/Notifications.
- **Design Pattern**:
  - Every tool implements a uniform `BaseTool` / MCP-compatible interface declaring: `name`, `description`, `input_schema`, `allowed_roles`, `requires_approval`, and `async execute(arguments, tenant)`.
  - Never expose raw database clients or shell exec directly to an LLM.

### Layer 4: Context & Memory Layer
- **Short-Term Memory**: Sliding window of recent conversation turns scoped by `tenant_id:user_id:session_id` (Redis / ElastiCache).
- **Long-Term Memory**: Persistent user preferences, learned constraints, and past agent action summaries scoped by `tenant_id:user_id` (DynamoDB / Postgres).
- **Vector Store**: Hybrid Dense + Sparse (BM25) search fused with Reciprocal Rank Fusion (RRF), Parent-Child (Small-to-Big) chunking, SHA-256 idempotent IDs, mandatory `tenant_id` & `access_roles` ACL payload filtering, and atomic alias swaps for zero-downtime re-indexing (Qdrant / pgvector / OpenSearch).
- **Knowledge Graph** *(optional / domain-dependent)*: Entity & relationship graph (Neo4j / Amazon Neptune) for multi-hop relational reasoning.

### Layer 5: Guardrails Layer (Safety & Control)
- **Input Guardrails**:
  - Prompt Injection & Jailbreak Detection (regex + classifier / managed API).
  - PII & Secrets Detection/Redaction (emails, SSNs, phone numbers, cloud access keys, tokens).
  - Toxicity / Hate / Abuse Detection & Policy/Compliance Checks (e.g., AWS Bedrock Guardrails).
  - Context Sanitization (scrub indirect prompt injections from retrieved docs and tool outputs).
- **Output Guardrails**:
  - Hallucination & Grounding Verification (lexical/NLI grounding score + valid citation index checking).
  - PII / Secrets Masking on generated answers before returning to caller.
  - Toxicity / Policy Compliance Check & Clean Abstention / Safe Refusal when evidence is missing.

### Layer 6: LLM Gateway Layer
- **Role**: Single choke point between the Agent Runtime and all foundation models (e.g., Stateless LiteLLM Proxy).
- **Capabilities**: Logical model aliases (`agent-reason`, `agent-fast`, `agent-embed`, `agent-rerank`), load balancing, cross-region & cross-provider failover/fallback, rate limiting & quotas, prompt/response caching, cost optimization (tiered routing: fast model for planning/grading, strong model for reasoning/coding), model versioning, policy enforcement, and audit logging.

### Layer 7: Model Layer
- **Proprietary Models**: Anthropic Claude, OpenAI GPT, Google Gemini, Amazon Nova, Cohere Rerank.
- **Open Source Models**: Llama, Mistral, Mixtral, Qwen, DeepSeek (via Bedrock, Groq, vLLM, or SageMaker).
- **Rule**: Embedding fallbacks MUST use the exact same embedding model and vector dimension across regions so vector spaces remain identical.

### Layer 8: Observability & Evaluation Layer
- **Logging**: Structured JSON logs with `request_id`, `tenant_id`, `user_id`, `latency_ms`, and error codes (RFC-7807). Never log raw PII or secrets.
- **Tracing**: Per-request distributed traces capturing `plan` steps, sub-agent transitions, `tool_calls` (arguments, RBAC status, latency), and LLM calls (OpenTelemetry / Langfuse / CloudWatch).
- **Metrics & Monitoring**: Token usage (`prompt_tokens`, `completion_tokens`), cost tracking, throughput, error/success rate, cache hit rate, grounding score, and user feedback (`👍/👎`).
- **Evaluation**:
  - *Offline CI Gate*: Golden dataset enforcing `HitRate@K`, `MRR@K`, `Faithfulness`, and agent trajectory assertions.
  - *Online Evals*: A/B or shadow evaluation, RAGAS metrics, human feedback triage, and regression testing.
- **Dashboards & Alerts**: Real-time latency (p50/p95/p99), error rate, token spend, and SLO/SLA alarms.

### Layer 9: Security & Governance Layer
- **Security Controls**: TLS 1.2+ in-transit, KMS encryption at-rest, Secrets Manager / keyless IAM Task Roles (zero static keys), VPC PrivateLink + WAFv2, least-privilege IAM, MCP/Tool RBAC permissions, sandboxed code execution, and content filtering.
- **Governance**: RBAC/ABAC enforcement, immutable audit trails, policy management, GDPR hard-delete (vectors + operational records + instant tenant cache invalidation), SOC2/ISO data classification, and retention TTLs.

### Layer 10: Infrastructure Layer
- **Reference AWS Mapping**:
  - Compute: ECS Fargate (API + LiteLLM Proxy + Async Ingestion Worker)
  - Network: Private VPC subnets, ALB + WAFv2, VPC PrivateLink (Bedrock/ECR/Logs) & Gateway Endpoints (S3/DynamoDB)
  - Storage & Queues: S3 (raw docs) → SQS (+ DLQ) → Worker; DynamoDB (On-Demand metadata/usage/feedback); ElastiCache Redis (cache/sessions/rate limits); Qdrant Cloud (hybrid vectors)
  - IaC: Modular Terraform (`vpc.tf`, `security_iam.tf`, `data_stores.tf`, `ecs.tf`, `observability.tf`)

### Layer 11: DevOps & Delivery Pipeline
- **CI**: `ruff` (lint + format), `mypy` (static typing), `pytest` (unit + integration in offline mode), `pip-audit` (dependency CVEs), Trivy (container image scan), and automated Eval Quality Gate.
- **CD**: Immutable SHA-tagged container builds pushed to ECR/Registry via keyless GitHub OIDC, rolling deployments with health-check circuit breakers.

### Layer 12: Human-in-the-Loop (Optional)
- High-risk tools (writes, deletions, external emails, financial actions) declare `requires_approval = True`.
- Orchestrator pauses execution, emits `pending_approval = True` with proposed action details, and resumes only after explicit human approval (via persistent graph checkpointing) alongside continuous `👍/👎` feedback capture.

---

## Canonical Repository Layout

```text
<project-root>/
├── .agents/
│   └── skills/                     # Reusable project skills
├── AGENTS.md                       # Always-on architectural rules for all LLMs
├── src/<pkg>/
│   ├── config.py                   # Typed Pydantic Settings
│   ├── exceptions.py               # Domain errors -> RFC-7807 HTTP responses
│   ├── logging_config.py           # Structured JSON logger + contextvars (request_id, tenant_id)
│   ├── models/schemas.py           # Pydantic v2 domain & API contracts
│   ├── api/
│   │   ├── main.py                 # FastAPI app, lifespan, middleware, error handlers
│   │   ├── deps.py                 # DI AppContainer, JWT/API-key auth, RBAC, rate limits
│   │   └── routes/                 # health.py, ingest.py, query.py, agent.py
│   ├── agents/                     # Layer 2: Planner, Researcher, Analyst, Coder, Executor, Orchestrator, MemoryManager
│   ├── tools/                      # Layer 3: BaseTool, ToolRegistry (RBAC), builtin & MCP tools
│   ├── retrieval/                  # Layer 4: Hybrid embedder, Qdrant/Vector store, reranker, query rewrite
│   ├── cache/                      # Layer 4: Tenant/user/role-scoped Redis cache, chat history, rate limiter
│   ├── storage/                    # Layer 4/8: DynamoDB/SQL operational store (docs, feedback, usage, long-term memory)
│   ├── guardrails/                 # Layer 5: InputGuardrail, OutputGuardrail, tool sanitization
│   ├── gateway/                    # Layer 6: LiteLLM OpenAI-compatible client, circuit breaker, offline mode
│   ├── ingestion/                  # Async/sync loaders, Parent-Child chunker, indexer, SQS worker
│   ├── prompts/                    # Versioned YAML prompt registry
│   └── evaluation/                 # Layer 8: Metrics (HitRate, MRR, Faithfulness, trajectory) & CLI runner
├── prompts/                        # Externalized versioned YAML templates (*_v1.yaml)
├── ui/                             # Layer 1: Streamlit / Web console
├── evals/                          # Golden dataset & sample corpus
├── load_tests/                     # Locust / k6 p95 SLO tests
├── infra/terraform/                # Layer 10: Modular IaC
├── tests/
│   ├── unit/                       # Fast isolated unit tests (offline mode)
│   └── integration/                # End-to-end API, multi-tenant ACL, SSE & guardrail tests
├── litellm_config.yaml             # Layer 6: Model routing, failover, retries
├── docker-compose.yml              # Full local stack
└── .github/workflows/              # Layer 11: CI quality/eval gate + keyless OIDC CD
```

---

## Core Data Contracts (Minimal Canonical Schemas)

Every Agentic AI app should define strongly-typed equivalents of these contracts:

- `TenantContext`: `tenant_id`, `user_id`, `roles: list[str]`
- `PlanStep`: `step_id`, `agent: Literal["researcher", "analyst", "coder"]`, `objective`, `tool_hint`
- `ExecutionPlan`: `intent`, `steps: list[PlanStep]`, `requires_synthesis`
- `ToolCallRecord`: `tool_name`, `arguments`, `status: Literal["success", "denied", "error", "pending_approval"]`, `output_preview`, `latency_ms`
- `AgentStepTrace`: `step_id`, `agent`, `objective`, `summary`, `tool_calls`, `latency_ms`, `prompt_tokens`, `completion_tokens`
- `AgentResponse`: `answer`, `plan`, `steps`, `citations`, `abstained`, `grounding_score`, `pending_approval`, `metadata`
