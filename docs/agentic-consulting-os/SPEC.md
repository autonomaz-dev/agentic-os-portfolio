# Technical System Specification — Agentic Consulting OS

Version 0.1 · Reference implementation specification

## 1. Logical architecture

Multi-tenant API-first application: web experience, domain APIs, durable workflow orchestration, agent runtime, knowledge/data services, integration adapters and trust/control plane. Begin with modular boundaries; extract independently deployed services when scale, ownership or release cadence justifies it.

## 2. Reference technology profile

- Web: React / Next.js / TypeScript.
- API: Python FastAPI, OpenAPI, async workers.
- Workflow: Temporal or equivalent durable workflow engine; LangGraph or Google ADK for agent supervisor/graph patterns.
- Data: PostgreSQL transactional store; object storage for artifacts; search/vector index for retrieval; optional graph store for relationship/knowledge graph.
- Messaging: managed Pub/Sub or Kafka-compatible event bus.
- Identity: enterprise OIDC/SAML IdP; OAuth2 service identities; optional SCIM.
- Runtime: Kubernetes or managed containers/serverless; Terraform IaC; signed CI/CD artifacts.
- Observability: OpenTelemetry traces, metrics, logs and centralized audit.
- Models: provider-agnostic model gateway and approved model registry.

These are reference choices, not mandatory vendor lock-in. Validate deployment profile against security, residency, scale and client constraints.

## 3. Bounded contexts and responsibilities

| Context | Responsibility |
|---|---|
| Identity & Tenant | Tenant, memberships, roles, policy context and SSO mapping |
| Client & Opportunity | Accounts, stakeholders, opportunities and pursuits |
| Engagement | Lifecycle, workstreams, milestones and assignments |
| Discovery & Evidence | Hypotheses, findings, interviews, evidence and confidence |
| Proposal & Commercial | Proposal versions, SOW sections, assumptions and review states |
| Delivery & Quality | Deliverables, RAID, decisions, reviews, change requests and gates |
| Knowledge | Assets, chunks, metadata, provenance and ACL-aware retrieval |
| Value Intelligence | KPI definitions, baselines, benefit plans, actuals and validation |
| Agent Orchestration | Agent registry, plans, runs, scoped memory and evaluations |
| Policy & Approval | Policy decisions, approvals, tool allowlists and audit |
| Integration Gateway | CRM/PSA/DMS/HRIS/client adapters, webhooks and sync state |

## 4. Agent catalogue

| Agent | Input → output | Default tier |
|---|---|---|
| Market Intelligence | Approved sources/account → sourced signal brief | A1 Recommend |
| Opportunity Qualification | Opportunity/rubric → scorecard, gaps and bid/no-bid recommendation | A1 |
| Discovery Planner | Scope/goals → interview plan and evidence checklist | A2 Prepare |
| Research & Evidence | Authorized queries → cited evidence pack | A2 |
| Discovery Synthesizer | Approved notes/evidence → themes, findings and contradictions | A2 |
| Strategy & Options | Validated findings → options, trade-offs and business-case draft | A2 |
| Architecture Advisor | Requirements/standards → architecture views and ADR draft | A2 |
| Proposal Composer | Approved scope/templates → proposal/SOW draft | A2 |
| Delivery Coordinator | Plans/status/RAID → variance alerts and report drafts | A2 |
| Knowledge Curator | Approved assets → candidate reusable asset and redaction proposal | A2 |
| Value Analyst | KPI definitions/approved metrics → benefit variance analysis | A1 |
| Quality & Risk Reviewer | Artifacts/policies → findings and gate recommendation | A1 |

Every run MUST include tenant, delegating user, engagement scope, purpose, policy context, allowed tools, data classification, autonomy tier, expiry, model version and correlation ID. Agent identity alone grants no authority.

## 5. Autonomy and tool execution

Portfolio tiers: A0 Observe; A1 Recommend; A2 Prepare; A3 Execute bounded reversible internal actions; A4 Orchestrate approved workflows; A5 Adaptive autonomy under separately approved policy. MVP defaults to A1/A2. External communication, contract/pricing changes, staffing commitments, client record updates, financial actions, deletion/export and material recommendations require policy evaluation and human approval as configured.

Tool gateway MUST validate identity, tenant, scope, purpose, arguments, idempotency, approval token, expiry and rate limits. Agents MUST NOT hold long-lived system credentials. All side effects go through an isolated executor using delegated identity.

## 6. Data model and invariants

Entities: tenants, users, memberships, roles, policies, clients, stakeholders, opportunities, pursuits, engagements, workstreams, tasks, milestones, deliverables, hypotheses, findings, evidence, sources, decisions, risks, issues, dependencies, proposals, proposal_versions, approvals, knowledge_assets, knowledge_chunks, agents, agent_runs, tool_invocations, evaluations, kpi_definitions, benefit_plans, benefit_observations, integration_connections and audit_events.

Every tenant-owned row MUST carry tenant_id. Client/engagement records SHOULD carry client_id and/or engagement_id. Cross-tenant references are invalid. Retrieval authorization occurs before content reaches a model. Evidence-backed findings link to source records. Approval binds to exact action, arguments, artifact version, scope, approver and expiry. Agent memory is explicitly scoped (run, engagement, tenant or approved shared asset); no implicit cross-client memory.

## 7. API surface (illustrative REST v1)

POST /v1/tenants/{tenant_id}/clients; POST /v1/clients/{client_id}/opportunities; POST /v1/opportunities/{id}/qualification-runs; POST /v1/engagements; GET /v1/engagements/{id}; POST /v1/engagements/{id}/discovery/hypotheses; POST /v1/engagements/{id}/evidence; POST /v1/engagements/{id}/findings; POST /v1/engagements/{id}/proposals/drafts; POST /v1/engagements/{id}/workstreams; POST /v1/engagements/{id}/approvals; POST /v1/agent-runs; GET /v1/agent-runs/{run_id}; POST /v1/tool-invocations/{id}/execute; POST /v1/engagements/{id}/value-plans; GET /v1/engagements/{id}/audit-events.

All mutating APIs require authenticated identity, tenant context, authorization, validation, correlation ID and idempotency. Use problem+json errors and publish versioned OpenAPI contracts.

## 8. Domain events

OpportunityQualified, EngagementCreated, DiscoveryEvidenceAdded, FindingSubmitted, FindingApproved, ProposalDrafted, ProposalApproved, EngagementMobilized, DeliverableSubmitted, DeliverableAccepted, ChangeRequestRaised, RiskEscalated, ApprovalRequested, ApprovalGranted, AgentRunCompleted, PolicyDenied, BenefitObserved and EngagementClosed. Envelopes include event_id, type, schema_version, timestamp, tenant, actor/delegator, aggregate_id, correlation_id and classification; avoid sensitive client content in event payloads.

## 9. Knowledge/RAG pipeline

Ingest only authorized sources; attach owner, client scope, license, sensitivity, source URI, version, effective date and retention. Parse/chunk with stable offsets; preserve page/section metadata; index with tenant/client ACLs. At query time authorize before retrieval, rank for freshness/source quality, return citations and log lineage. Permission changes and deletion invalidate indexes, caches and derived memory.

## 10. Security and operations

OIDC/SAML; IdP MFA; RBAC+ABAC; client information barriers; encryption in transit/at rest; managed keys as needed; secrets vault; egress allowlists; DLP; secure SDLC; signed builds; vulnerability scanning; backup/restore; data residency and retention; append-only audit. Separate product telemetry from client content. Break-glass is time-bound, approved and audited.

Adopt PRD SLO targets after validation. Implement retries with budgets, circuit breakers, idempotent consumers, dead-letter queues, backpressure, graceful model-provider degradation, regional recovery and tested runbooks. AI availability is distinct from core workspace availability.

## 11. Agent evaluation and release gates

Evaluate task success, citation correctness, groundedness, completeness, policy compliance, prompt-injection resistance, leakage, tool-argument validity, latency, cost and human override. Use versioned golden datasets with synthetic/de-identified examples. Block promotion for critical safety/privacy failures or material regression. Record prompt, model, tool, index and policy versions per run.

## 12. Definition of done

Threat model/data classification complete; API/event contracts reviewed; tenant-isolation tests pass; authorization and approval tests pass; agent evaluation suite passes; audit events verified; dashboards/runbooks exist; migration and rollback tested; accessibility/security scans pass; service owner and support tier assigned.