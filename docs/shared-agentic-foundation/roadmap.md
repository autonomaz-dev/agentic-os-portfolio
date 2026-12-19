# Shared Agentic Foundation — Implementation Roadmap
Version 1.0 · Indicative sequencing

| Phase | Duration | Scope | Exit gate |
|---|---:|---|---|
| F0 Architecture & product discovery | 2–3 weeks | Capability boundaries, product consumers, threat model, tenancy, integration choices, service ownership | Signed reference architecture and prioritized backlog |
| F1 Secure control foundation | 4–6 weeks | Tenant/principal model, identity integration, registry, policy PDP/PEP, audit, secrets and baseline observability | Isolation and policy enforcement tests pass |
| F2 Governed execution vertical slice | 6–8 weeks | Agent runtime contract, workflow state, model gateway, tool gateway, approval binding, isolated executor | End-to-end governed run with attributable audit |
| F3 Knowledge & interoperability | 4–6 weeks | ACL-aware retrieval, context/memory policies, connector contracts, MCP/A2A boundary support | Cross-product context and tool access verified |
| F4 Evaluation & fleet operations | 4–6 weeks | Eval harness, release gates, SLO dashboards, incident/kill switch, cost attribution | Critical eval and operational exercises pass |
| F5 Product onboarding & federation | 6–10 weeks | SDKs, golden paths, developer portal, product templates, multi-domain onboarding | Two or more products onboard independently |
| F6 Optimization & scale | Continuous | Advanced policy automation, semantic fabric, regional resilience, portfolio value intelligence | Unit economics, risk posture and outcomes improve |

## First vertical slice
Onboard one product and one low-risk workflow: authenticate user → resolve tenant → start registered A1/A2 agent → retrieve authorized knowledge → call model gateway → propose a read-only tool operation → policy decision → trace and audit → evaluation → return result. Add write actions only after approval-bound execution is proven.

## Workstreams
Platform product; identity/security; agent runtime; policy/governance; knowledge/data; integration/protocol; developer experience; AgentOps/evaluation; SRE/FinOps; product adoption and value.

## Team
Platform product manager; enterprise/platform architect; IAM/security engineer; backend/runtime engineers; agent engineer; data/knowledge engineer; SRE/observability; QA/evaluation engineer; privacy/responsible AI advisor; developer experience engineer.

## Risks and mitigations
Over-centralization: federate product ownership and domain logic. Platform sprawl: require adoption evidence and capability owner. Vendor lock-in: contracts and portability tests. Unsafe delegation: execution-time authorization and exact approval binding. Cost growth: budgets and per-product unit economics. Low adoption: SDKs, golden paths and product co-design.

## Success criteria
A product team can onboard a governed agent quickly; every consequential action is attributable and policy checked; tenant boundaries withstand adversarial tests; eval gates prevent unsafe promotion; platform reliability and unit cost are measurable; and at least two distinct products reuse the foundation without surrendering domain autonomy.
