# Agentic Consulting OS — Implementation Roadmap

## Delivery approach

Build a thin, secure end-to-end slice before broad automation. Establish engagement context, evidence, approvals and audit before increasing agent autonomy.

| Phase | Indicative duration | Scope | Exit gate |
|---|---:|---|---|
| P0 Discovery & architecture | 2–3 weeks | Design partner, personas, workflows, classification, threat model, integrations, KPI baseline, ADRs | Signed scope, security model and pilot measures |
| P1 Secure foundation | 4–6 weeks | Tenant/identity, RBAC/ABAC, audit, engagement domain, gateway, integration skeleton, CI/CD, observability | Tenant isolation and authorization tests pass |
| P2 Lifecycle MVP | 6–8 weeks | Opportunity, discovery/evidence, proposal, delivery, approvals, value plan, document integration | Pilot completes lifecycle with traceability and human review |
| P3 Supervised agents | 4–6 weeks | Research, synthesis, proposal, reporting agents, retrieval, evals, tool gateway | Eval gates pass; no unapproved side effects |
| P4 Scale & intelligence | 6–10 weeks | Skills/staffing, portfolio analytics, connectors, methodology configuration, value analytics | Multi-practice pilot, SLO and unit economics validated |

Durations are planning estimates; validate against team size, integrations, security review and procurement.

## Workstreams

Product/methodology; domain and data architecture; UX; platform/identity/integration; knowledge engineering; agent engineering/evaluation; security/privacy/legal; change/adoption/value measurement.

## Pilot

Select one practice and a small number of engagements with willing sponsors. Use synthetic or explicitly approved data in early testing. Baseline cycle time, effort, rework, quality, margin and client feedback. Use a comparison cohort where feasible. Do not infer ROI from model usage or document counts alone.

## Release gates

- Product: owner, validated journey, acceptance criteria and baseline.
- Data: authority, classification, provenance, retention, access and deletion verified.
- Security: threat model, tenant isolation, identity, secrets, egress and penetration tests.
- Agent: eval set, prompt-injection tests, tool authorization, human override and rollback.
- Operations: SLOs, dashboards, alerts, incident runbooks, restore and cost attribution.
- Adoption: training, workflow fit, feedback and accountable process owner.

## Initial team

Product lead; consulting practice lead; enterprise/solution architect; UX; 2–3 full-stack engineers; backend/integration engineer; data/knowledge engineer; agent/ML engineer; platform/SRE; security/privacy advisor; QA/evaluation engineer; change/adoption lead. Roles may be combined, but control ownership must remain explicit.

## Risks

Client confidentiality leakage; AI recommendations mistaken for assurance; low adoption; CRM/PSA integration complexity; unclear client IP vs reusable methods; model cost/latency/availability; unproven ROI.

## Pilot success

Users complete a real engagement workflow; client boundaries are demonstrated; material outputs have provenance and human review; all tool actions are policy-controlled; reliability/security gates pass; and improvements are demonstrated against agreed baselines without degrading quality or trust.
