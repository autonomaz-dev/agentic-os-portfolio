# Product Requirements Document — Agentic Consulting OS

Version 0.1 · Draft for product and architecture review

## Executive summary

Agentic Consulting OS (ACOS) is a multi-tenant, engagement-centric platform to acquire, shape, deliver and measure consulting work. It combines consulting workflows, enterprise knowledge, bounded agent assistance, governed tool execution and value intelligence. It integrates with rather than replaces CRM, PSA/ERP, HR, document, collaboration, finance and client systems of record.

## Problem

Consulting work is fragmented across CRM, email, documents, spreadsheets, project tools and individual expertise. Context is repeatedly reconstructed; evidence and decisions are hard to trace; proposal-to-delivery handoffs lose assumptions; quality varies; staffing and knowledge discovery are inefficient; and realized value is weakly measured. Uncontrolled generative AI adds confidentiality, accuracy, IP and accountability risks.

## Vision

A trusted consulting operating system where every engagement has a governed digital workspace, connected knowledge, explicit lifecycle, traceable evidence and decisions, coordinated human-agent teams and measurable outcomes.

## Goals

- Common lifecycle from opportunity to value realization.
- Reduce research, synthesis, artifact-production and reporting effort.
- Preserve provenance, client boundaries, approval history and auditability.
- Improve proposal consistency, delivery quality, knowledge reuse and staffing visibility.
- Measure productivity, quality, margin, adoption and client outcomes.
- Configure methodologies, practices, industries and client controls.

## Non-goals for MVP

Do not replace CRM/PSA/ERP/HRIS/DMS or client systems of record. Do not autonomously approve pricing, contracts, legal positions, staffing commitments or material recommendations. Do not pool client-confidential data across tenants or train shared models on it by default. Do not represent generated analysis as professional assurance.

## Personas and jobs

| Persona | Job |
|---|---|
| Managing partner / practice leader | Pipeline, delivery health, capacity, risk and value visibility |
| Account / pursuit leader | Qualify opportunities and develop proposals |
| Engagement partner | Govern scope, outcomes, quality, risk and commercial commitments |
| Engagement manager | Mobilize teams and manage workstreams, decisions, RAID and deliverables |
| Consultant / architect | Research, analyze options, create artifacts and collaborate |
| Knowledge manager | Curate reusable methods and assets with IP controls |
| Resource manager | Match skills, availability, seniority and economics |
| Risk / compliance reviewer | Enforce confidentiality, independence and quality gates |
| Client sponsor / owner | Review evidence, make decisions and validate outcomes |
| Platform / AI administrator | Configure tenants, integrations, agents, policies and evaluations |

## MVP capabilities

1. Tenant, identity, role, client and engagement workspace management.
2. Opportunity intake, qualification and lifecycle state.
3. Discovery workspace: interviews, evidence register, hypotheses, findings and approvals.
4. Knowledge search across approved assets with citations and access filtering.
5. Proposal/SOW workspace: templates, scope, assumptions, deliverables, milestones and review.
6. Delivery workspace: workstreams, tasks, RAID, decisions, deliverables, client reviews and change requests.
7. Value plan: baseline, KPI, benefit owner, target, cadence and status.
8. Bounded agents for research, discovery synthesis, proposal drafting, delivery reporting and knowledge retrieval.
9. Policy-mediated tool gateway, approval queue, audit trail and evaluation dashboard.
10. Initial integrations: SSO, one CRM, one document/collaboration platform and one PSA/project system.

## Key journeys and acceptance criteria

**Opportunity qualification:** generate a cited qualification brief, gaps, risks and confidence; authorized user approves or rejects bid/no-bid; decision owner and rationale are auditable.

**Discovery:** define goals, stakeholders and access boundaries; capture evidence; agent proposes themes and hypotheses; findings link to evidence or are explicitly labeled assumptions; client-facing findings require reviewer approval.

**Proposal:** draft approach, workplan, deliverables, assumptions, exclusions and value measures from approved context; legal/commercial review required; no SOW is sent or committed without authorized approval.

**Delivery:** track workstreams, milestones, decisions, risks, issues, dependencies and client feedback; agent drafts status/variance; manager validates before publication; freshness and evidence links visible.

**Value:** define KPI formula, baseline, target, source, owner and cadence; distinguish forecast, realized, attributed and client-validated value.

## Functional requirements

- FR01 Tenant isolation and client/engagement scopes.
- FR02 Configurable lifecycle, stage gates, roles and approval matrices.
- FR03 Searchable, versioned engagement and knowledge records.
- FR04 Evidence, citation, provenance and confidence tracking.
- FR05 Agent runs declare purpose, tools, data scope and autonomy tier.
- FR06 Human approval for sensitive, external, financial, legal or irreversible actions.
- FR07 Tool execution only through policy gateway; agents hold no long-lived system credentials.
- FR08 Append-only audit events for sensitive access, agent runs, approvals and changes.
- FR09 Evaluate grounding, task success, safety, latency, cost and human override.
- FR10 Integration adapters support retries, idempotency and reconciliation.
- FR11 Value plans and benefit reporting.
- FR12 Export, retention and closure controls.

## Initial NFR targets (validate in discovery)

| Area | Target |
|---|---|
| Availability | 99.9% monthly core workspace API |
| Performance | p95 <500 ms common non-AI API reads; AI latency measured separately |
| Scale | Planning target 10k users, 1k concurrent sessions, 5k active engagements; load-test required |
| Security | SSO, IdP MFA, RBAC+ABAC, encryption, secrets vault, least privilege |
| Isolation | Tenant isolation across identity, API, storage, retrieval, cache, logs and agent memory |
| Privacy | Data minimization, purpose limitation, residency/retention/deletion and DLP controls |
| Audit | Append-only trace for sensitive reads/actions, approvals, tool execution and exports |
| Resilience | Initial RPO ≤15 min, RTO ≤4 h; validate by tier |
| Accessibility | WCAG 2.2 AA target |
| Observability | Distributed traces, correlation IDs, structured logs, metrics, run lineage and cost |
| AI assurance | Versioned evals, prompt/model/tool capture, release gates and rollback |

## Success measures

Baseline before pilot: opportunity qualification cycle time; proposal turnaround; discovery synthesis effort; administrative hours; deliverable first-pass acceptance; rework; staffing time-to-fill; permitted knowledge reuse; engagement margin; client satisfaction; benefit realization; citation validity; unsafe tool-call rate; human override rate; cost per successful task.

## Release plan

R0 Foundation: tenant/identity, engagement model, audit, integration framework and policy gateway. R1 Lifecycle MVP: opportunity, discovery, proposal, delivery, value plan and approved knowledge search. R2 Supervised agents: research, synthesis, proposal and reporting with evaluation and approval. R3 Intelligence: skills/staffing, portfolio analytics, methodology intelligence and advanced integrations.

## Risks

Confidentiality leakage; hallucinated advice; methodology mismatch; integration fragility; agent overreach; low adoption; unproven ROI. Mitigate with ACL-aware retrieval, evidence provenance, human review, configurable methodology, adapter contracts, least privilege, training and baseline/control cohorts.

## Decisions to validate

Initial customer segment; deployment/residency model; first CRM/PSA/DMS vendors; IdP; methodology; retention/IP policy; model strategy; pilot practice; workflow engine and search infrastructure.