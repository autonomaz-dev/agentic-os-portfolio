# Agentic Consulting OS — Domains & Sub-domains

Version 0.1 · Architecture baseline

## Mission and boundary

ACOS supports consulting firms, internal consulting organizations and transformation advisory teams across the full consulting lifecycle. It is not simply a chatbot, CRM, project-management tool or document repository. It is the orchestration and intelligence layer connecting existing systems, consulting workflows, reusable knowledge and measurable client outcomes.

Value chain: Sense → Qualify → Discover → Shape → Propose → Mobilize → Deliver → Assure → Realize Value → Learn.

Systems of record remain authoritative: CRM for accounts/opportunities; PSA/ERP for contracts, staffing and financials; HRIS for people and skills; document platforms for controlled artifacts; client systems for client facts and transactions.

## Level 1 domains and Level 2 sub-domains

| ID | Domain | Sub-domains |
|---|---|---|
| D01 | Market & Industry Intelligence | Market sensing; sector intelligence; competitor analysis; regulatory horizon scanning; technology radar; client signals; account whitespace; research provenance |
| D02 | Client & Relationship Intelligence | Client 360; stakeholder maps; relationship graph; buying-center intelligence; account plans; interaction history; sentiment; partner ecosystem |
| D03 | Opportunity & Commercial Management | Lead qualification; opportunity scoring; pursuit orchestration; win strategy; bid/no-bid; deal economics; pricing/margin; commercial risk; forecasting |
| D04 | Consulting Discovery & Diagnosis | Engagement intake; problem framing; interviews; current-state assessment; capability/process maturity; data/technology assessment; root-cause analysis; evidence register; hypotheses |
| D05 | Strategy & Transformation Design | Strategic options; target outcomes; business case; capability strategy; operating model; transformation roadmap; portfolio prioritization; scenario analysis; benefits map |
| D06 | Enterprise & Solution Architecture | Business; application; data; technology/cloud; integration; security architecture; architecture decisions; transition states; standards and patterns |
| D07 | Proposal & Engagement Contracting | Proposal authoring; SOW; scope/assumptions; deliverables; milestones; acceptance criteria; resourcing; fees; legal/commercial review; approvals |
| D08 | Engagement & Program Delivery | Engagement setup; work breakdown; workstreams; sprint planning; RAID; dependencies; steering; deliverables; client collaboration; change control; closure |
| D09 | Knowledge & Research Intelligence | Knowledge graph; ontology; ingestion; RAG/GraphRAG; source quality; evidence synthesis; reusable assets; lessons learned; citations; IP/retention controls |
| D10 | Talent, Skills & Workforce | Consultant profiles; skills ontology; competency assessment; staffing/utilization; team composition; availability; learning; coaching; expert network; capacity |
| D11 | Quality, Risk & Compliance | Quality gates; methodology compliance; independence/conflicts; privacy; information barriers; regulatory obligations; AI risk; security review; audit; remediation |
| D12 | Client Experience & Collaboration | Client portal; engagement workspace; communication; workshops; feedback; satisfaction; escalation; decision log; co-creation; handover |
| D13 | Value & Benefits Realization | KPI baselines; value hypotheses; benefit owners; leading/lagging indicators; tracking; financial validation; adoption; attribution; value leakage; reporting |
| D14 | Finance, Resource & Operations | Project economics; time/expense; utilization; revenue interfaces; cost-to-serve; capacity planning; vendors; operational analytics; profitability |
| D15 | Agentic Intelligence & Orchestration | Agent registry; skills/tools; supervisor; workflow orchestration; planning; memory; retrieval; delegation; approvals; agent identity; evaluation; runtime policy |
| D16 | Platform, Data & Integration | Identity; tenant management; API/events; data products; metadata; observability; model gateway; deployment; CI/CD; IaC; backup/DR; configuration |

## Cross-cutting domains

- Governance & accountability: decision rights, RACI, policy lifecycle, approvals, audit and exceptions.
- Trust, security & privacy: identity, tenant boundaries, least privilege, encryption, residency, retention, DLP, secrets and incident response.
- Responsible AI & assurance: model inventory, risk classification, evaluations, red-teaming, grounding, explainability, drift and release gates.
- Knowledge stewardship: ownership, classification, licensing, client confidentiality, provenance, freshness and reuse permissions.
- Change & adoption: readiness, communications, training, adoption telemetry and operating-model transition.
- FinOps & value engineering: model/tool cost, workload economics, unit economics, budgets and value-to-cost measures.

## Personas

Managing partner; practice leader; account executive; pursuit manager; engagement partner; engagement manager; consultant; enterprise/solution architect; data/AI engineer; PMO lead; knowledge manager; resource manager; risk/compliance officer; finance controller; client sponsor; client workstream owner; platform administrator; AI governance reviewer.

## Canonical business objects

Client, Account, Stakeholder, Opportunity, Pursuit, Proposal, Contract/SOW, Engagement, Workstream, Deliverable, Requirement, Hypothesis, Finding, Evidence, Source, Decision, Risk, Issue, Dependency, Milestone, Resource, Skill, Team, Cost, KPI, Benefit, ValueCase, KnowledgeAsset, Methodology, Agent, Tool, Run, Approval, Evaluation, Policy, AuditEvent. Each object carries stable ID, tenant/client scope, owner, lifecycle state, timestamps, provenance and classification.

## Core workflows

1. Signal-to-pursuit: signal → account context → opportunity → qualification → bid/no-bid.
2. Discovery-to-diagnosis: intake → access boundaries → interviews/research → evidence → synthesis → validated findings.
3. Strategy-to-roadmap: outcomes → options → business case → target architecture/operating model → roadmap → investment decision.
4. Proposal-to-mobilization: scope → deliverables → staffing/economics → legal/risk review → approval → SOW → baseline.
5. Delivery-to-assurance: plan → execute → artifacts → quality review → client acceptance → change control.
6. Value-to-learning: baseline → benefit owner → telemetry → validation → value report → reusable lessons.

## MVP priority

Prioritize D02, D03, D04, D07, D08, D09, D11, D13, D15 and D16 foundations. Add deeper D01, D05, D06, D10, D12 and D14 capabilities in subsequent releases. Build a vertical slice from opportunity qualification through discovery, proposal, delivery and value reporting.