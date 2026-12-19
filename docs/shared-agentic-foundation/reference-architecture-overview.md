# Shared Agentic Foundation — Reference Architecture Overview
Version 1.0 | Architecture purpose, scope and design principles

## 1. What is the Reference Architecture for?

The Reference Architecture is the reusable blueprint that explains **how Industry OS products and Functional OS products connect to shared enterprise intelligence and execute work safely**. It is the bridge between the conceptual capability model and implementable solution architectures.

It is used to:
- Align business, product, enterprise architecture, platform engineering, security, data and operations teams on one target structure.
- Define what is shared centrally and what remains owned by each Functional OS or industry domain.
- Provide repeatable patterns for identity, context, agent invocation, orchestration, approvals, tool access, evidence and value measurement.
- Guide solution architecture, platform investment, API/event design, deployment decisions and architecture reviews.
- Prevent duplicated runtimes, identity systems, policy engines, knowledge services and telemetry pipelines.
- Trace strategy and business outcomes through capabilities, services, agents, workflows and systems of record.

It is **not** a single application, a mandatory deployment topology, a replacement for detailed solution architecture, or a mandate to centralize domain data and business logic.

## 2. Architecture scope

The architecture connects seven concerns:
1. Industry specialization: sector ontology, regulatory context, industry workflows and system integrations.
2. Functional products: 15 cross-industry Functional OS products, each with its own domain model, agents, workflows, data products and outcomes.
3. Shared intelligence: Enterprise Intelligence, Business Intelligence and Intelligence Foundation capabilities.
4. Agentic platform: Control, Execution and Assurance planes.
5. Shared services: reusable identity, policy, registry, runtime, orchestration, mesh, memory, knowledge, data, model, evaluation and platform services.
6. Enterprise integration: human users, external actors, APIs, events, data products and systems of record.
7. Value and learning: outcome measurement, cost attribution, evidence, feedback and continuous improvement.

## 3. Architecture at a glance

Industry OS products specialize the experience and domain context. Functional OS products compose reusable business and technical capabilities. They consume Shared Agentic Foundation capabilities through governed service contracts. The Agentic Platform provides the common control, execution and assurance mechanisms. Functional OS products remain accountable for domain decisions, workflows, authoritative data semantics and business outcomes.

### Three intelligence groups
- **Enterprise Intelligence:** direction, strategy execution, enterprise architecture, portfolio/investment, governance/risk and organization/change.
- **Business Intelligence:** business architecture, value architecture, process intelligence, product/service management, market/customer intelligence and enterprise economics.
- **Intelligence Foundation:** cognitive/context engineering, reasoning, planning/learning, memory, knowledge, agent runtime/mesh, data/integration, model services, platform engineering, trust/security and AgentOps.

### Agentic Platform planes
- **Control Plane:** identity, tenant, policy, authorization, registry, lifecycle, configuration, approval and delegation.
- **Execution Plane:** agent runtime, workflow orchestration, planning, tool execution, agent mesh, APIs, events and connectors.
- **Assurance Plane:** evaluation, observability, audit, security, compliance, reliability, resilience and release evidence.

The Value Plane is a cross-cutting outcome and measurement model, not simply a final processing tier.

## 4. Core architecture principles

1. Federated domain ownership; shared reusable platform.
2. API/event contracts before implementation coupling.
3. Identity-bound, purpose-bound, tenant-scoped requests.
4. Least privilege and short-lived delegated authority for agents.
5. Separate permission to retrieve information from permission to take action.
6. Consequential actions require policy evaluation, and approval where risk policy requires it.
7. Durable workflows with idempotency, retries, timeouts, compensation and recovery.
8. Provenance for context, retrieved evidence, model/version, tool calls and decisions.
9. Evaluation and observability are built into the lifecycle, not bolted on.
10. Value attribution at tenant, product, workflow and agent levels where feasible.
11. Human accountability remains explicit; autonomy is earned through evidence and risk controls.
12. Technology choices remain replaceable behind stable contracts where practical.

## 5. Ownership boundaries

| Concern | Shared Foundation | Industry / Functional OS |
|---|---|---|
| Identity and trust | Common identity, tenant resolution, delegated agent identity primitives | Domain roles, access requirements and business purpose |
| Policy | Policy runtime, decision/enforcement interface and common policy lifecycle | Domain rules, control objectives, risk classification and approvals |
| Agents | Runtime primitives, registry and interoperability standards | Domain agent definitions, prompts/instructions, skills, tools and ownership |
| Knowledge | Shared retrieval, graph, metadata and provenance services | Domain ontology extensions, curated content and stewardship |
| Data | Integration patterns and shared data access controls | Domain data products, authoritative semantics and source-of-record ownership |
| Workflow | Common orchestration primitives | End-to-end domain workflow, business state and exception decisions |
| Assurance | Common telemetry, audit and evaluation framework | Domain test cases, quality thresholds and business acceptance |
| Value | Cost attribution and measurement primitives | Outcome definition, baseline, benefit owner and realization |

## 6. Architecture views and when to use them

| View | Question answered | Main audience |
|---|---|---|
| Capability view | What abilities exist and who owns them? | Business and enterprise architects |
| Logical reference view | What components and boundaries make up the system? | Solution and platform architects |
| Interaction view | How does a governed agent workflow execute? | Engineering, security and operations |
| Information view | What context, data and evidence move across boundaries? | Data, knowledge, privacy and security teams |
| Deployment view | Where are components deployed and how are they isolated? | Cloud, network, platform and SRE teams |
| Assurance view | How are risks, quality, audit and resilience controlled? | Security, risk, compliance and operations |
| Value view | How are outcomes and costs measured? | Product, finance and business owners |

## 7. How to apply the reference architecture

1. Identify the business outcome and accountable product owner.
2. Select the Industry OS context and relevant Functional OS.
3. Map required capabilities to the three Shared Foundation intelligence groups.
4. Select shared services from the service catalog; do not create local duplicates without an approved reason.
5. Define domain agents, workflows, systems of record, data products and human checkpoints.
6. Define trust boundaries, identity, policies, data classification and action permissions.
7. Specify API/event contracts, failure behavior, SLOs and deployment constraints.
8. Define evaluation datasets, acceptance thresholds, audit evidence and operational runbooks.
9. Establish baselines, benefit owners, cost attribution and outcome measures.
10. Validate architecture decisions and incrementally deliver a vertical slice.

## 8. First governed vertical slice

Authenticate principal and tenant → resolve purpose and delegated authority → assemble permission-filtered context → plan and reason → evaluate policy → request human approval when required → invoke authorized tool → verify post-condition → record audit/evaluation evidence → measure outcome and cost.

This vertical slice should be the first end-to-end proof of the architecture before broad agent proliferation.

## 9. Related artifacts

- [Functional OS capability mapping](functional-os-capability-mapping.md)
- [Shared Foundation service catalog](service-catalog.md)
- [Shared Agentic Foundation model](shared-agentic-foundation-model.md)
- [Security and NFR baseline](reference-architecture-security-nfr.md)
- [Interaction and sequence patterns](reference-architecture-interactions.md)
- [Deployment and operating model](reference-architecture-deployment.md)
