# Functional OS ↔ Shared Agentic Foundation Capability Mapping
Version 1.0 | Portfolio architecture baseline

## Purpose
Maps the 15 cross-industry Functional OS to the Shared Agentic Foundation's three intelligence groups. This is a logical capability view, not a deployment topology. Capabilities describe stable abilities; services and implementation contracts are cataloged separately.

## Relationship semantics
- P — Primary: core responsibility of the Functional OS; shared services may still be consumed.
- S — Supporting: materially contributes to the Functional OS mission.
- C — Consuming: consumes a shared capability without owning its implementation.
- O — Optional: needed only for selected products, industries or deployments.

## Capability identifiers
### Enterprise Intelligence (EI)
- EI-01 Strategy & Enterprise Direction
- EI-02 Strategy Execution & Performance
- EI-03 Enterprise Architecture Intelligence
- EI-04 Portfolio & Investment Management
- EI-05 Enterprise Governance, Risk & Compliance
- EI-06 Organization, Workforce & Change

### Business Intelligence (BI)
- BI-01 Business Architecture & Operating Model
- BI-02 Value Architecture & Benefits Realization
- BI-03 Business Process Intelligence
- BI-04 Product & Service Management
- BI-05 Business Model, Customer & Market Intelligence
- BI-06 Enterprise Economics & Financial Intelligence

### Intelligence Foundation (IF)
- IF-01 Cognitive Architecture & Context Engineering
- IF-02 Reasoning & Decision Intelligence
- IF-03 Planning, Learning & Adaptation
- IF-04 Memory & Context Services
- IF-05 Knowledge & Semantic Fabric
- IF-06 Agent Engineering & Runtime
- IF-07 Agent Mesh & Interoperability
- IF-08 Data, API & Integration Fabric
- IF-09 Model & Inference Services
- IF-10 Platform Engineering & Developer Experience
- IF-11 Trust, Identity & Security Fabric
- IF-12 Evaluation, Observability & AgentOps

## 15 × 24 mapping matrix
| Functional OS | Enterprise Intelligence | Business Intelligence | Intelligence Foundation |
|---|---|---|---|
| Enterprise OS | P: EI-01–EI-06 | P: BI-01–BI-04, BI-06; S: BI-05 | P: IF-01–IF-12 (enterprise composition) |
| Research OS | S: EI-01, EI-04, EI-05 | P: BI-04; S: BI-02, BI-03, BI-06 | P: IF-01–IF-05, IF-09, IF-12; S: IF-06, IF-08, IF-10, IF-11 |
| Innovation OS | P: EI-01, EI-04; S: EI-02, EI-05 | P: BI-02, BI-04–BI-06; S: BI-01 | P: IF-01–IF-03, IF-05, IF-06, IF-09, IF-12; S: IF-04, IF-08, IF-10, IF-11 |
| Architecture OS | P: EI-03; S: EI-01, EI-02, EI-04, EI-05 | P: BI-01; S: BI-02–BI-04 | P: IF-02, IF-05, IF-08, IF-10; S: IF-01, IF-04, IF-06, IF-11, IF-12 |
| Engineering OS | S: EI-03, EI-05 | P: BI-04; S: BI-01, BI-03, BI-06 | P: IF-06–IF-12; S: IF-01–IF-05 |
| Knowledge OS | S: EI-03, EI-05, EI-06 | P: BI-01; S: BI-02–BI-04 | P: IF-01, IF-04, IF-05, IF-08, IF-09, IF-11, IF-12; S: IF-02, IF-03, IF-06, IF-10 |
| Cognitive OS | S: EI-01, EI-03, EI-05 | P: BI-01, BI-03; S: BI-02, BI-04 | P: IF-01–IF-05, IF-09, IF-12; S: IF-06–IF-08, IF-11 |
| Workforce OS | P: EI-06; S: EI-01, EI-02, EI-05 | P: BI-01; S: BI-03, BI-04, BI-06 | P: IF-01, IF-03, IF-04, IF-06, IF-11, IF-12; S: IF-02, IF-05, IF-08–IF-10 |
| Governance OS | P: EI-05; S: EI-01–EI-04, EI-06 | P: BI-01; S: BI-02–BI-04, BI-06 | P: IF-11, IF-12; S: IF-01, IF-02, IF-04–IF-10 |
| Security OS | P: EI-05; S: EI-03 | S: BI-01, BI-03 | P: IF-07, IF-08, IF-10–IF-12; S: IF-01, IF-04, IF-06, IF-09 |
| Data OS | S: EI-03, EI-05 | P: BI-01; S: BI-02, BI-03, BI-05, BI-06 | P: IF-04, IF-05, IF-08–IF-12; S: IF-01, IF-02, IF-06, IF-07 |
| Platform OS | P: EI-03; S: EI-04, EI-05 | P: BI-04, BI-06; S: BI-01 | P: IF-06–IF-12; S: IF-01, IF-02, IF-04, IF-05 |
| Decision OS | S: EI-01–EI-05 | P: BI-01, BI-02, BI-05, BI-06; S: BI-03, BI-04 | P: IF-01–IF-05, IF-09, IF-12; S: IF-06, IF-08, IF-11 |
| Process OS | S: EI-02, EI-03, EI-05, EI-06 | P: BI-01, BI-03; S: BI-02, BI-04, BI-06 | P: IF-01–IF-03, IF-06–IF-08, IF-11, IF-12; S: IF-04, IF-05, IF-09, IF-10 |
| Value OS | P: EI-01, EI-02, EI-04; S: EI-03, EI-05 | P: BI-02, BI-06; S: BI-01, BI-03–BI-05 | P: IF-01, IF-02, IF-05, IF-08, IF-09, IF-12; S: IF-03, IF-04, IF-06, IF-10, IF-11 |

## Standard Functional OS architecture contract
Every Functional OS implements nine domain-owned components:
1. Functional domain model — bounded contexts, entities, terminology, events and ownership.
2. Functional intelligence — domain reasoning, knowledge, decision models and specialist expertise.
3. Functional agent catalog — agent specifications, skills, tools, identity references and lifecycle.
4. Functional workflow model — end-to-end journeys, state machines, orchestration and exception paths.
5. Functional experience — user journeys, workspaces, APIs and collaboration surfaces.
6. Functional data products — domain-owned data products, semantic models, contracts and source-of-record links.
7. Functional governance — domain policies, risk classification, approvals, controls and accountability.
8. Functional evaluation — domain quality criteria, test sets, outcome measures and operational acceptance.
9. Functional value model — outcomes, KPIs, baselines, benefit owners and realized value.

## Ownership rules
| Concern | Shared Foundation owns | Functional OS owns |
|---|---|---|
| Identity and tenant | Identity services, federation, tenant isolation and delegated agent identity | Functional roles, access requirements and business context |
| Policy | Policy runtime, decision and enforcement points | Domain policies, risk requirements and control intent |
| Agents and runtime | Runtime primitives, registry contracts, mesh and lifecycle standards | Functional agent definitions, skills, tools and workflow composition |
| Knowledge | Shared graph, retrieval, metadata and provenance services | Domain ontology extensions, curated knowledge and stewardship |
| Data | Integration patterns, gateways and common contracts | Domain data products, authoritative semantics and source-of-record |
| Evaluation | Common evaluation framework, telemetry and fleet signals | Domain test sets, acceptance thresholds and outcome criteria |
| Value | Attribution and measurement primitives | Outcome definitions, baselines, benefit owners and realization |

## Mapping metadata
Each relationship should be stored with mapping ID, Functional OS ID, foundation capability ID, relationship type, ownership, criticality, rationale, scope boundary, service/data/policy contract references, current and target maturity, accountable owner, lifecycle status, version and review date.

## Governance
- Functional OS product owners propose mappings; foundation capability owners validate shared-service dependencies.
- Enterprise Architecture arbitrates overlaps, ownership conflicts and promotion of new shared capabilities.
- Promote a capability to shared status only when reuse, consistency, risk reduction or economics justify it.
- Do not centralize a capability merely because several OSs use it; retain domain ownership where semantics and outcomes differ.
- Review mappings during portfolio planning and after material strategy, regulatory, product or platform changes.
- Reuse stable capability IDs across catalogs, architecture decisions, roadmaps, APIs and scorecards.

## Validation checklist
- Every Functional OS has a product owner and domain steward.
- Every functional capability maps to foundation capabilities or an approved exception.
- Shared capabilities have accountable service owners and published contracts.
- Domain policies, workflows and source-of-record data remain functionally owned.
- No duplicate shared identity, policy, runtime, telemetry or model gateway without an approved rationale.
- Every mapping has a rationale, relationship type and criticality.
- Outcomes trace to workflows, agents and supporting foundation services.

## Architecture references
Capability maps should describe stable organizational abilities independently of current implementation. Matrices then connect capabilities to strategy, value streams, services and architecture building blocks. See the TOGAF Business Architecture guidance and Thoughtworks capability mapping playbook.