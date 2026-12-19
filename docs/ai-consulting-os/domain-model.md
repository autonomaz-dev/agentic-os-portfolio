# AI Consulting OS — Domains & Sub-domains

Version 0.1 · Architecture baseline

## Mission and boundary

AI Consulting OS (AICOS) is an operating model and digital platform for an AI consulting business or AI transformation practice. It manages the end-to-end journey from market signal and client problem discovery through AI opportunity selection, value-case validation, data and AI readiness, solution architecture, delivery, production adoption, and measurable business outcomes.

AICOS is not a generic chatbot, model development workbench, CRM, PSA, cloud platform or replacement for client systems of record. It is the orchestration and intelligence layer connecting consulting methods, client context, reusable IP, engineering delivery, governed AI capabilities and value realization.

Value chain: Sense → Engage → Discover → Prioritize → Prove Value → Architect → Build → Validate → Deploy → Adopt → Operate → Optimize.

Systems of record remain authoritative: CRM for accounts and opportunities; PSA/ERP for contracts, staffing and financials; HRIS for skills; client platforms for data and business transactions; cloud/ML platforms for deployed workloads; ITSM for incidents and changes; finance systems for realized financial outcomes.

## Level 1 domains and Level 2 sub-domains

| ID | Domain | Sub-domains |
|---|---|---|
| A01 | AI Market & Ecosystem Intelligence | Industry signals; AI technology radar; model/provider landscape; competitor intelligence; regulation horizon scanning; partner ecosystem; use-case patterns; market sizing |
| A02 | Client & Business Context | Client 360; business strategy; operating model; stakeholder map; business capabilities; process landscape; pain points; constraints; business glossary |
| A03 | AI Opportunity & Portfolio Management | Opportunity intake; use-case taxonomy; opportunity scoring; portfolio dependencies; prioritization; demand management; AI maturity; portfolio governance |
| A04 | Discovery & Problem Framing | Business problem statement; user research; process discovery; jobs-to-be-done; baseline metrics; root-cause analysis; hypotheses; discovery evidence; success criteria |
| A05 | Value Engineering & Business Case | Value pools; value hypotheses; benefit trees; cost baseline; ROI/NPV/payback; cost-to-serve; value attribution; sensitivity analysis; benefit ownership |
| A06 | Data & AI Readiness | Data inventory; data quality; lineage; access and rights; platform readiness; skills readiness; operating-model readiness; security/privacy readiness; readiness scorecard |
| A07 | AI Strategy & Target Operating Model | AI strategy; capability roadmap; build/buy/partner; federated vs centralized model; AI CoE; product teams; roles and decision rights; adoption strategy; investment roadmap |
| A08 | AI Solution & Enterprise Architecture | AI reference architecture; application architecture; data architecture; model architecture; RAG/GraphRAG; agentic architecture; integration; cloud/platform; security architecture; ADRs |
| A09 | Data Engineering & Knowledge Systems | Data ingestion; lakehouse/data products; semantic layer; knowledge graph; ontology; document intelligence; vector indexing; retrieval; data contracts; governance metadata |
| A10 | AI/ML & Agent Engineering | ML lifecycle; feature engineering; training/fine-tuning; evaluation; prompt engineering; RAG; agent design; orchestration; tool integration; multimodal; model routing |
| A11 | AI Platform & MLOps/AgentOps | Model registry; feature/model serving; inference gateway; agent runtime; CI/CD; evaluation pipelines; observability; prompt/model versioning; deployment; rollback; FinOps |
| A12 | Responsible AI, Security & Governance | AI inventory; risk classification; privacy; security; threat modeling; fairness; explainability; human oversight; policy controls; compliance mapping; audit; incident response |
| A13 | AI Product & Experience Design | Product discovery; user journeys; UX/UI; conversational design; human-agent collaboration; accessibility; product analytics; feedback loops; product management |
| A14 | AI Transformation Delivery | Delivery mobilization; backlog; agile execution; engineering standards; testing; integration; release management; change control; quality gates; program/portfolio delivery |
| A15 | Adoption, Change & Workforce | Change impact; communications; role redesign; skills taxonomy; learning paths; enablement; champions; adoption telemetry; trust; operating procedures |
| A16 | Production Operations & Value Realization | SRE; model/agent operations; incident/problem management; drift; reliability; usage analytics; unit economics; benefits tracking; value validation; continuous improvement |

## Cross-cutting domains

- Enterprise governance and accountability: decision rights, architecture review, risk acceptance, policy lifecycle and audit.
- Trust, security and privacy: identity, least privilege, data boundaries, encryption, residency, retention, DLP and incident response.
- Responsible AI assurance: risk tiers, evaluation, fairness, robustness, explainability, human oversight and release gates.
- Knowledge and IP stewardship: provenance, licensing, client confidentiality, reuse rights and retention.
- Platform engineering and developer experience: paved roads, templates, golden paths, IaC and self-service.
- Value engineering and FinOps: value-to-cost, model/token/inference economics, cloud cost, unit economics and benefits attribution.

## Personas

CEO/business sponsor; CIO/CTO; Chief AI Officer; business product owner; AI transformation leader; engagement partner; AI/enterprise architect; data architect; data engineer; ML engineer; AI/agent engineer; platform engineer; security/privacy officer; responsible AI reviewer; product designer; change lead; SRE/operations lead; finance/value controller; client process owner; end user.

## Canonical business objects

Client, Account, Stakeholder, BusinessCapability, BusinessProcess, AIUseCase, Opportunity, Hypothesis, Evidence, Baseline, KPI, ValueCase, Benefit, ReadinessAssessment, DataAsset, DataProduct, KnowledgeAsset, Model, Prompt, Agent, Tool, Workflow, ArchitectureDecision, SolutionBlueprint, Experiment, Evaluation, Risk, Control, Policy, Product, BacklogItem, Release, Deployment, Incident, AdoptionMetric, CostRecord, Approval, AuditEvent. Each object carries stable ID, tenant/client scope, owner, lifecycle state, timestamps, provenance and classification.

## Core workflows

1. Signal-to-opportunity: market/client signal → business context → AI use case → qualification → portfolio intake.
2. Discovery-to-value case: problem framing → baseline → hypotheses → value pools → cost/risk assumptions → validated business case.
3. Readiness-to-roadmap: data/platform/people/governance assessment → gaps → target operating model → sequenced roadmap.
4. Architecture-to-blueprint: requirements → solution options → architecture → build/buy decisions → security/governance review.
5. Build-to-production: backlog → data/model/agent engineering → evaluation → integration → release approval → deployment.
6. Adoption-to-value: workflow integration → training/change → usage telemetry → outcome measurement → benefits validation → optimization.

## MVP priority

Prioritize A02–A08, A10–A12, A14 and A16 foundations. Establish a vertical slice from discovery and use-case prioritization through value case, architecture, supervised prototype, evaluation and production-readiness decision. Expand platform automation, enterprise-scale adoption and portfolio optimization in subsequent releases.
