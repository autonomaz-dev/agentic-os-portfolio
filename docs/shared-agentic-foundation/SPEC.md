# Technical Specification — Shared Agentic Foundation
Version 1.0 · Reference implementation

## 1. Logical planes
- Experience plane: developer portal, product workspaces, approval and operations consoles.
- Control plane: identity federation, registry, policy, configuration, quotas, lifecycle and governance.
- Execution plane: agent runtimes, durable workflows, model gateway, tool gateway and sandbox.
- Knowledge/data plane: retrieval, semantic services, memory, data products and integration fabric.
- Assurance plane: evaluation, observability, audit, security detection and value intelligence.

These are logical responsibilities, not mandatory network or deployment tiers.

## 2. Core services
Identity broker; tenant/context resolver; agent registry; capability catalog; policy decision point (PDP); policy enforcement points (PEPs); approval service; workflow engine; agent runtime; model gateway; MCP/tool gateway; A2A gateway; context builder; memory service; knowledge retrieval; connector framework; event backbone; audit ledger; evaluation service; telemetry pipeline; cost/value ledger; developer portal.

## 3. Runtime contract
Each run request includes: run_id, tenant_id, product_id, principal_id, delegating_user_id where applicable, agent_id/version, purpose, risk_class, autonomy_tier, allowed_data_scopes, allowed_tool_scopes, policy_context, model_policy, expiry, correlation_id and idempotency_key.

Run lifecycle: accepted → authorized → planned → executing → awaiting_approval (optional) → verifying → completed | failed | cancelled | quarantined. State transitions are durable and auditable.

## 4. Governed execution path
1. Authenticate caller and resolve tenant/product context.
2. Verify agent registration, ownership, lifecycle and attestation as required.
3. Resolve user delegation and effective permissions.
4. Build context only from authorized sources.
5. Apply input, content and risk policies.
6. Invoke approved model endpoint through model gateway.
7. Validate proposed tool call against registry, schema, purpose and scope.
8. PDP returns allow/deny/approval-required with policy version and reason.
9. PEP enforces decision; approval service issues single-use, short-lived token bound to exact payload.
10. Isolated executor obtains delegated short-lived credential and executes.
11. Verify postconditions, record result and emit audit/trace.
12. Update workflow state; compensate or escalate on failure.

## 5. Registry contracts
Agent manifest: ID, name, purpose, owner, product/tenant scope, version, risk class, autonomy tier, runtime, model policy, tools, data scopes, memory profile, eval suite, SLO, support owner, lifecycle status, provenance and approval.
Tool manifest: ID, owner, description, input/output schema, read/write classification, scopes, data classification, idempotency, timeout, rate limits, side-effect class, approval rule, executor and version.
Model manifest: provider/endpoint, model/version, approved use, region, data handling, retention, capabilities, limits, evaluation evidence, fallback and lifecycle.
All manifests are versioned, signed where appropriate and reviewed before promotion.

## 6. API and event surface
Illustrative APIs: POST /v1/runs; GET /v1/runs/{id}; POST /v1/policy/evaluate; POST /v1/approvals; POST /v1/tool-invocations/{id}/execute; GET /v1/agents; POST /v1/agents; GET /v1/models; POST /v1/evaluations; POST /v1/releases/{id}/promote; POST /v1/agents/{id}/revoke.
Events: AgentRegistered, AgentVersionPromoted, AgentRevoked, RunStarted, PolicyDecisionIssued, ApprovalRequested, ApprovalGranted, ToolInvocationExecuted, EvaluationCompleted, ReleasePromoted, IncidentRaised, CostUsageRecorded.
All APIs require authenticated tenant context, authorization, validation, idempotency for mutations and correlation IDs.

## 7. Storage and isolation
Relational store for metadata and workflow references; object store for artifacts; vector/search index for authorized knowledge; graph store only where semantic relationships justify it; event store/bus for asynchronous contracts; append-only audit storage. Enforce tenant partitioning and client scope in every data path. Retrieval authorization precedes content delivery to models. Cache keys include tenant, principal/entitlement and policy version. No global memory by default.

## 8. Resilience and failure behavior
Fail closed for authorization, policy, tenant resolution and high-risk tool execution. Define bounded fail-open only for explicitly low-risk non-sensitive read paths. Use timeouts, retry budgets, circuit breakers, deduplication, idempotency, durable checkpoints, dead-letter queues and compensating actions. Provider failure routes to approved fallback or graceful degradation; never silently downgrade safety controls. Global and per-agent kill switches; quarantine and credential revocation.

## 9. Technology profile
Provider-neutral contracts; example GCP profile may use Cloud IAM, Apigee, GKE/Cloud Run, Vertex AI, Pub/Sub, BigQuery, Cloud Logging/Monitoring and Secret Manager. Portable options include Kubernetes, Terraform, OpenTelemetry, PostgreSQL, Kafka-compatible events, OpenAPI, MCP and A2A where appropriate. Select components against threat model, residency, scale and existing enterprise platforms.
