# Shared Agentic Foundation — Capability Model
Version 2.0 | Expanded three-intelligence capability taxonomy

The three intelligence groups are logical capability groupings. They share common identity, policy, data, knowledge, platform and assurance contracts; they are not separate technology silos.

## 1. Enterprise Intelligence

| Capability | Domain coverage |
|---|---|
| Strategy & Enterprise Direction | Vision and mission; strategic intent and themes; positioning; objectives, OKRs and KPI hierarchy; strategic/scenario planning; external sensing; strategy formulation, refresh and communication. |
| Strategy Execution & Performance | Strategy-to-execution traceability; initiative orchestration; execution reviews; ownership; dependencies and decisions; outcome tracking; corrective actions; realization analytics. |
| Enterprise Architecture Intelligence | Business, data, application, technology and AI architecture; capability maps; value streams; principles; standards; target states; transition roadmaps; architecture decisions; impact analysis; technical debt. |
| Portfolio & Investment Management | Portfolio strategy; demand intake; investment cases; funding; prioritization; capacity; dependencies; program/project governance; benefits; portfolio health and assurance. |
| Enterprise Governance, Risk & Compliance | Decision rights; policies; controls; enterprise risk; regulatory obligations; control testing; audit; third-party risk; privacy and records; AI/model risk; exceptions and remediation. |
| Organization, Workforce & Change | Organization design; operating model; roles and accountability; workforce planning; skills and talent; human-agent workforce design; change and transformation; adoption; learning and culture. |

## 2. Business Intelligence

| Capability | Domain coverage |
|---|---|
| Business Architecture & Operating Model | Business models; capability maps and assessments; business domains; value streams; operating models; services; rules and decision rights; capability ownership and traceability. |
| Value Architecture & Benefits Realization | Value thesis; drivers and pools; value hypotheses; benefit maps; KPI trees; baselines and targets; benefit ownership; ROI/NPV/payback; unit economics; value leakage; assurance. |
| Business Process Intelligence | Process taxonomy; discovery; process mining; conformance; performance; decision models; workflow orchestration; controls; redesign; simulation; ownership. |
| Product & Service Management | Product strategy; discovery; requirements; experience design; roadmap; lifecycle; release/adoption; product analytics; pricing/economics; service catalog and service levels. |
| Business Model, Customer & Market Intelligence | Segments; journeys; propositions; channels; revenue models; partner ecosystems; market sizing; competitive intelligence; customer lifetime value; retention; sales/commercial intelligence. |
| Enterprise Economics & Financial Intelligence | FP&A; budgets and forecasts; management accounting; cost allocation; capital allocation; profitability; cash flow; commercial/contract economics; cost-to-serve; unit economics. |

## 3. Intelligence Foundation

| Capability | Domain coverage |
|---|---|
| Cognitive Architecture & Context Engineering | Cognitive patterns; context engineering and assembly; task decomposition; cognitive workflows; working state; relevance/freshness; provenance. |
| Reasoning & Decision Intelligence | Reasoning/inference; evidence evaluation; constraint/causal/symbolic reasoning; decision models; uncertainty; multi-criteria analysis; decision lineage; human decision support. |
| Planning, Learning & Adaptation | Goal decomposition; hierarchical planning; scheduling; dependencies; simulation; feedback/replanning; reinforcement learning; organizational learning; policy-constrained adaptation. |
| Memory & Context Services | Working/session, episodic, semantic, procedural and workflow memory; scoping; indexing; retrieval; summarization; TTL; correction/deletion; provenance/access. |
| Knowledge & Semantic Fabric | Knowledge stewardship; ontologies; taxonomies; knowledge graph; metadata/catalog; semantic models; RAG/GraphRAG; entity resolution; provenance; quality and lifecycle. |
| Agent Engineering & Runtime | Agent specifications; design patterns; manifests; identity; tools/skills/actions; runtime harness; supervisor/planner/worker; durable workflows; state/checkpoints; delegation; retries; compensation; sandboxing. |
| Agent Mesh & Interoperability | Discovery; registry; A2A; MCP; routing; handoff; federation; protocol/schema translation; trust negotiation; mesh topology and telemetry. |
| Data, API & Integration Fabric | Data architecture/products; governance/quality; contracts/lineage; API management; events; connectors; adapters; semantic integration; synchronization; privacy/residency. |
| Model & Inference Services | Model registry/lifecycle; gateway/routing; inference serving; prompt/templates; fine-tuning; quotas; latency/capacity; fallback; evaluation/safety/provenance. |
| Platform Engineering & Developer Experience | Cloud foundations; Kubernetes/serverless; developer portal/SDKs; golden paths; IaC; CI/CD/GitOps; artifact security; environments/secrets; API products; reliability/portability. |
| Trust, Identity & Security Fabric | Human/workload/agent identity; federation; tenant isolation; authentication/authorization; least privilege; delegation; policy-as-code; privacy; AI safety; threat modeling; red teaming; audit; approvals and exceptions. |
| Evaluation, Observability & AgentOps | Evaluation suites; offline/online/continuous evals; quality/safety; traces/logs/metrics; observability; SLOs; drift/regression; incidents; release assurance; rollback; fleet operations; FinOps. |

## 4. Shared capability contracts

- Every capability has an accountable owner, defined consumers, service boundary, policies, lifecycle and measurable outcomes.
- Domain-owned business data remains authoritative in its system of record; shared services manage reusable metadata, contracts and authorized projections.
- Identity and authorization are enforced at retrieval and action time.
- Agent and tool registry entries do not themselves grant invocation permission.
- Memory is scoped by tenant, domain and purpose with retention, provenance and deletion controls.
- Consequential actions are auditable, recoverable and approval-bound according to risk.
- Evaluation and observability evidence informs release gates and autonomy levels.
- Costs and benefits are attributable to product, tenant, workflow and agent.

## 5. Capability maturity

- L0 Ad hoc: isolated implementation and local controls.
- L1 Governed pilot: named owner, identity, approved data/tools, human review, audit and basic evaluation.
- L2 Reusable: standard contracts, registry, templates, policy gateway, shared telemetry and repeatable deployment.
- L3 Federated enterprise: multi-domain mesh, delegated identity, shared semantic fabric, fleet governance and chargeback/showback.
- L4 Optimized: continuous evaluation, risk-adaptive autonomy, outcome-linked optimization and portfolio-level learning.

Maturity is assessed per capability and product, not as a blanket certification of all agents.
