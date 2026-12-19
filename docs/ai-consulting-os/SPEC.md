# Technical System Specification — AI Consulting OS

Version 0.1 · Reference implementation specification

## 1. Logical architecture

Multi-tenant, API-first platform with consulting workspace, domain services, durable workflow orchestration, AI/agent runtime, knowledge and evidence services, integration adapters, evaluation pipelines, production telemetry ingestion and a trust/control plane. Start with modular boundaries; extract independently deployed services when scale, ownership or release cadence justifies it.

## 2. Reference technology profile

- Web: React / Next.js / TypeScript.
- API: Python FastAPI, OpenAPI, async workers.
- Workflow: Temporal or equivalent durable workflow engine; LangGraph or Google ADK for explicit agent orchestration.
- Data: PostgreSQL transactional store; object storage for artifacts; search/vector index for retrieval; optional graph store for enterprise knowledge and relationships.
- Data/AI: client-approved lakehouse/warehouse and feature/model platforms; MLflow or equivalent model registry where appropriate.
- Messaging: managed Pub/Sub or Kafka-compatible event bus.
- Identity: enterprise OIDC/SAML IdP; OAuth2 service identities; optional SCIM.
- Runtime: Kubernetes or managed containers/serverless; Terraform IaC; signed CI/CD artifacts.
- AI platform: provider-agnostic model gateway, approved model registry, inference routing and budget controls.
- Observability: OpenTelemetry plus model/agent traces, evaluations, cost and business telemetry.

These are reference choices, not mandatory vendor lock-in. Validate against client cloud, residency, security, scale and procurement constraints.

## 3. Bounded contexts and responsibilities

| Context | Responsibility |
|---|---|
| Identity & Tenant | Tenant, memberships, roles, policy context and SSO mapping |
| Client & Business Context | Client profile, capabilities, processes, stakeholders and constraints |
| Use-case Portfolio | AI use cases, scoring, prioritization, dependencies and lifecycle |
| Discovery & Evidence | Problem statements, hypotheses, evidence, baselines and findings |
| Value Engineering | Value pools, cost models, scenarios, benefit owners and validation |
| Readiness & Strategy | Maturity assessments, gaps, target operating model and roadmap |
| Architecture | Solution blueprints, patterns, ADRs and architecture reviews |
| Knowledge | Assets, chunks, metadata, provenance and ACL-aware retrieval |
| AI Engineering | Experiments, datasets, models, prompts, agents, tools and evaluations |
| Platform & Operations | Environments, deployments, telemetry, SLOs, incidents and FinOps |
| Responsible AI & Policy | Risk classification, controls, approvals, policy decisions and audit |
| Delivery & Adoption | Backlog, milestones, releases, change, training and adoption outcomes |
| Integration Gateway | CRM/PSA/DMS/cloud/ITSM/data/AI telemetry adapters and sync state |

## 4. Agent catalogue

| Agent | Input → output | Default tier |
|---|---|---|
| Market & Technology Research | Approved sources → sourced trend and capability brief | A1 Recommend |
| Business Discovery | Client context/interviews → problem framing and evidence gaps | A2 Prepare |
| Use-case Strategist | Problems/processes → candidate use cases and prioritization rationale | A1 |
| Value Engineer | Baselines/assumptions → value case, scenarios and sensitivity | A2 |
| AI Readiness Assessor | Approved evidence → readiness scorecard and remediation gaps | A1 |
| AI Solution Architect | Requirements/constraints → architecture options and ADR draft | A2 |
| Data & Knowledge Architect | Data inventory → data/knowledge architecture and governance gaps | A2 |
| AI/Agent Design Assistant | Requirements → model/RAG/agent design and test plan | A2 |
| Evaluation Analyst | Test/eval outputs → quality, risk and release-gate report | A1 |
| Responsible AI Reviewer | System inventory/evidence → control gaps and review recommendation | A1 |
| Delivery Coordinator | Backlog/status/risks → delivery report and dependency alerts | A2 |
| Adoption & Value Analyst | Usage/KPI telemetry → adoption insights and benefit variance | A1 |

Every run MUST include tenant, delegating user, initiative scope, purpose, policy context, allowed tools, data classification, autonomy tier, expiry, model version and correlation ID. Agent identity alone grants no authority.

## 5. Autonomy and tool execution

Portfolio tiers: A0 Observe; A1 Recommend; A2 Prepare; A3 Execute bounded reversible internal actions; A4 Orchestrate approved workflows; A5 Adaptive autonomy under separately approved policy. MVP defaults to A1/A2. Production releases, model/provider changes, external communication, financial commitments, access changes, data exports/deletion and material business decisions require policy evaluation and human approval as configured.

Tool gateway MUST validate identity, tenant, scope, purpose, arguments, idempotency, approval token, expiry and rate limits. Agents MUST NOT hold long-lived system credentials. All side effects go through an isolated executor using delegated identity.

## 6. Data model and invariants

Entities: tenants, users, memberships, roles, policies, clients, stakeholders, business_capabilities, business_processes, ai_use_cases, opportunities, hypotheses, evidence, baselines, kpi_definitions, value_cases, benefits, readiness_assessments, data_assets, knowledge_assets, solution_blueprints, architecture_decisions, experiments, datasets, models, prompts, agents, tools, workflows, evaluations, risks, controls, approvals, products, backlog_items, releases, deployments, incidents, adoption_metrics, cost_records, integration_connections and audit_events.

Every tenant-owned row MUST carry tenant_id. Client/initiative records SHOULD carry client_id and/or initiative_id. Cross-tenant references are invalid. Retrieval authorization occurs before content reaches a model. Value claims link to formula, baseline, source, owner and validation status. Model/agent releases link to versioned evaluation evidence and approval. Agent memory is explicitly scoped; no implicit cross-client memory.

## 7. API surface (illustrative REST v1)

POST /v1/tenants/{tenant_id}/clients; POST /v1/clients/{client_id}/ai-use-cases; POST /v1/ai-use-cases/{id}/qualification-runs; POST /v1/initiatives; GET /v1/initiatives/{id}; POST /v1/initiatives/{id}/discovery/evidence; POST /v1/initiatives/{id}/value-cases; POST /v1/initiatives/{id}/readiness-assessments; POST /v1/initiatives/{id}/architecture/blueprints; POST /v1/initiatives/{id}/experiments; POST /v1/agent-runs; GET /v1/agent-runs/{run_id}; POST /v1/evaluations; POST /v1/deployments/{id}/release-approvals; GET /v1/initiatives/{id}/adoption-metrics; GET /v1/initiatives/{id}/audit-events.

All mutating APIs require authenticated identity, tenant context, authorization, validation, correlation ID and idempotency. Use problem+json errors and publish versioned OpenAPI contracts.

## 8. Domain events

AIUseCaseSubmitted, UseCasePrioritized, ValueCaseValidated, ReadinessAssessmentCompleted, ArchitectureApproved, ExperimentCompleted, EvaluationFailed, EvaluationPassed, RiskRaised, ApprovalRequested, ApprovalGranted, ModelRegistered, AgentRegistered, ReleaseApproved, DeploymentPromoted, IncidentOpened, AdoptionMilestoneReached, BenefitObserved and InitiativeClosed. Envelopes include event_id, type, schema_version, timestamp, tenant, actor/delegator, aggregate_id, correlation_id and classification; avoid sensitive client content in event payloads.

## 9. Knowledge and retrieval pipeline

Ingest only authorized sources; attach owner, client scope, license, sensitivity, source URI, version, effective date and retention. Parse/chunk with stable offsets; preserve page/section metadata; index with tenant/client ACLs. At query time authorize before retrieval, rank for freshness/source quality, return citations and log lineage. Permission changes and deletion invalidate indexes, caches and derived memory. Separate reusable firm IP from client-confidential artifacts and enforce explicit reuse rights.

## 10. Evaluation and production telemetry

Maintain versioned offline and online evaluations for task quality, groundedness, retrieval relevance, robustness, fairness where applicable, safety, privacy leakage, tool correctness, latency and cost. Production telemetry must connect technical signals (availability, latency, errors, drift, token/inference cost) to product signals (task completion, user feedback, adoption) and business outcomes (cycle time, quality, revenue, cost, risk reduction). Do not infer business value from usage alone.

## 11. Security and operations

OIDC/SAML; IdP MFA; RBAC+ABAC; client information barriers; encryption in transit/at rest; managed keys as needed; secrets vault; egress allowlists; DLP; secure SDLC; signed builds; vulnerability scanning; backup/restore; data residency and retention; append-only audit. Separate product telemetry from client content. Break-glass is time-bound, approved and audited.

Adopt PRD SLO targets after validation. Implement retries with budgets, circuit breakers, idempotent consumers, dead-letter queues, backpressure, graceful model-provider degradation, regional recovery and tested runbooks. AI availability is distinct from core workspace availability.

## 12. Definition of done

Threat model/data classification complete; API/event contracts reviewed; tenant-isolation tests pass; authorization and approval tests pass; evaluation suite passes; production-readiness evidence recorded; audit events verified; dashboards/runbooks exist; migration and rollback tested; accessibility/security scans pass; service owner and support tier assigned.
