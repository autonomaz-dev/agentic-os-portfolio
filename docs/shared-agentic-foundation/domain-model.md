# Shared Agentic Foundation — Domain Model
Version 1.0

## Bounded contexts

| Context | Responsibility | Core entities |
|---|---|---|
| Tenant & Identity | Tenant, user, workload and agent identity; federation and delegation | Tenant, Principal, AgentIdentity, Membership, Credential, Delegation |
| Policy & Trust | Policy lifecycle, risk, decisions, approvals and exceptions | Policy, Rule, RiskClass, Decision, Approval, Exception, Control |
| Registry & Catalog | Discoverable governed assets and lifecycle | Agent, Skill, Tool, Model, Workflow, Connector, Capability |
| Runtime & Orchestration | Execution, plans, state, checkpoints and workflow coordination | Run, Plan, Task, Session, Checkpoint, Handoff, Invocation |
| Mesh & Protocol | Agent-to-agent and agent-to-tool interoperability | AgentCard, Route, Federation, MCPServer, A2AConversation |
| Context & Memory | Scoped context, memory and decision lineage | ContextPack, MemoryRecord, Summary, DecisionRecord |
| Knowledge & Semantics | Sources, ontologies, graph, retrieval and provenance | Source, KnowledgeAsset, Chunk, Entity, Relation, Citation |
| Data & Integration | API, event, connector and data product contracts | APIContract, EventSchema, Connector, DataProduct, SyncJob |
| Model & Inference | Model access, routing, quotas and prompt assets | ModelEndpoint, ModelVersion, PromptTemplate, RoutePolicy, Usage |
| Platform & Delivery | Environments, pipelines, artifacts and deployments | Environment, Build, Artifact, Release, Deployment |
| Evaluation & Operations | Quality, safety, reliability, incidents and telemetry | EvalSuite, EvalRun, Trace, Metric, SLO, Incident |
| Human Operations | Reviews, escalations, override and accountability | Reviewer, QueueItem, Escalation, Override, RACI |
| Value & Economics | Cost and outcome measurement | CostRecord, Budget, KPI, Baseline, Benefit, ValueCase |

## Canonical invariants
- Every asset has immutable ID, owner, tenant or explicitly approved shared scope, lifecycle status and version.
- Every agent has a business purpose, accountable human owner, risk classification, autonomy tier, runtime profile and retirement path.
- Every run records initiator/delegator, tenant, purpose, data scope, tool scope, policy version, model/agent versions, correlation ID and expiry.
- Every tool invocation is authorized at execution time; registry presence does not grant access.
- Approval is bound to exact action, arguments, artifact/version, scope, approver and expiry; material changes invalidate it.
- Data access is authorized before retrieval and again at the action boundary where relevant.
- Memory is explicitly scoped and governed by TTL, provenance, access, correction and deletion rules.
- Events carry schema version, tenant, actor, aggregate, timestamp, classification and correlation/causation IDs.
- Audit records are tamper-evident and retained according to policy.
- Cross-tenant references and implicit cross-client memory are prohibited.

## Shared vs product-owned data
Shared foundation owns platform metadata, registries, policy definitions, execution metadata, control evidence and aggregated operational telemetry. Domain products own business records, domain ontology extensions, workflow state and client-specific content. The foundation may index references and authorized projections but does not claim source-of-record authority.
