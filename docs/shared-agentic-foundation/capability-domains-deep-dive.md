# Shared Agentic Foundation — Capability Domain Deep Dive

Version 1.0

The fifteen capability domains define reusable platform capabilities. Each domain has a named owner, canonical entities, service contract, security invariants, conformance tests and lifecycle policy. Domain products can extend business semantics but cannot weaken shared controls.

## Identity, Tenant & Trust

**Intent:** Establishes verifiable identities and strict tenant boundaries for people, workloads, agents and services.

**Capabilities:** Human federation; workload identity; agent identity; tenant and client hierarchy; delegated authority; secrets and keys; trust relationships; session lifecycle..

**Entities:** Tenant, Principal, AgentIdentity, Membership, Credential, Delegation, TrustAttestation.

**Services:** Identity broker; tenant resolver; policy attribute service; secrets integration; credential issuer; federation adapter..

**Controls:** Every agent identity has an owner and purpose; delegated credentials are short-lived and audience/scope bound; tenant context is mandatory; no shared generic agent credential.

**Acceptance tests:** Cross-tenant access tests; token audience/scope validation; revocation propagation; identity lifecycle audit..

**Service contract:** Identity and scope resolution before every run and action.

## Policy, Risk & Responsible AI

**Intent:** Defines enforceable policy and accountable risk decisions across the agent lifecycle.

**Capabilities:** Risk classification; policy-as-code; PDP/PEP; privacy and safety controls; content and action rules; human approval; exception and waiver lifecycle..

**Entities:** Policy, Rule, RiskClass, Decision, Approval, Exception, Control.

**Services:** Policy authoring and decision service; enforcement adapters; approval service; control mapping registry; risk register..

**Controls:** Policy decisions occur outside model reasoning; deny by default; approvals bind exact action and expire; material payload changes invalidate approval.

**Acceptance tests:** Policy coverage; false allow/deny tests; approval replay tests; exception aging; control evidence completeness..

**Service contract:** A policy result is a versioned decision with reason, scope, obligations and evidence.

## Agent & Capability Registry

**Intent:** Provides governed discovery and lifecycle management for agents, tools, models, workflows and reusable skills.

**Capabilities:** Catalog; manifests; ownership; capability taxonomy; versioning; dependency mapping; certification; promotion; deprecation and revocation..

**Entities:** Agent, Skill, Tool, Model, Workflow, Connector, Capability, ManifestVersion.

**Services:** Registry API; manifest validator; catalog UI; signing/attestation verifier; lifecycle controller; dependency graph..

**Controls:** Registration is not authorization; manifests are versioned; owner, purpose, risk, autonomy, tools, data scopes, evaluation and support path are mandatory.

**Acceptance tests:** Manifest completeness; stale asset ratio; ownership coverage; revocation time; reuse rate..

**Service contract:** Only approved versions are discoverable for production execution.

## Agent Runtime & Orchestration

**Intent:** Executes agent reasoning and multi-step workflows with durable state and bounded authority.

**Capabilities:** Supervisor; planning; state/checkpointing; durable workflow; delegation; retries; compensation; concurrency; run cancellation; sandbox handoff..

**Entities:** Run, Plan, Task, Session, Checkpoint, Handoff, Invocation.

**Services:** Runtime harness; workflow engine; state store; planner/supervisor; executor broker; run API..

**Controls:** Every run has immutable context and correlation; tool actions are independently authorized; retries are bounded and idempotent; run can be cancelled or quarantined.

**Acceptance tests:** Run completion; recovery; retry amplification; state consistency; execution trace coverage..

**Service contract:** Separate model-generated plans from deterministic workflow state transitions.

## Agent Mesh & Interoperability

**Intent:** Enables controlled discovery, routing and collaboration across agents and tools, including federated domains.

**Capabilities:** Agent discovery; A2A routing; MCP tool/context access; trust negotiation; protocol adapters; federation; capability negotiation; routing policy..

**Entities:** AgentCard, Route, Federation, MCPServer, A2AConversation, TrustRelationship.

**Services:** Agent directory; A2A gateway; MCP gateway; federation broker; protocol adapters; routing and trust policy..

**Controls:** No implicit trust across mesh; remote agent calls are delegated and scoped; payload and identity provenance retained; external capabilities require registration and policy.

**Acceptance tests:** Federation trust coverage; route success; protocol errors; cross-domain authorization tests; handoff completion..

**Service contract:** Interoperability is a protocol boundary, not a substitute for identity, authorization or governance.

## Context, Memory & Cognitive Services

**Intent:** Builds task-relevant context and governed memory for reasoning continuity without uncontrolled retention.

**Capabilities:** Context assembly; session/task memory; summaries; episodic and semantic memory; planning patterns; decision lineage; retention and correction..

**Entities:** ContextPack, MemoryRecord, Summary, DecisionRecord, MemoryPolicy.

**Services:** Context builder; memory API; summarizer; retrieval adapters; memory lifecycle controller; decision log..

**Controls:** Memory is purpose- and tenant-scoped; provenance and TTL required; sensitive data minimized; correction/deletion supported; cross-client reuse prohibited by default.

**Acceptance tests:** Context relevance; memory retrieval precision; stale memory rate; deletion propagation; leakage tests..

**Service contract:** Memory is an explicitly governed data product, not an invisible model side effect.

## Knowledge & Semantic Fabric

**Intent:** Creates trusted enterprise meaning through metadata, ontology, graph and grounded retrieval.

**Capabilities:** Ontology/taxonomy; metadata; entity resolution; knowledge graph; RAG/GraphRAG; citations; provenance; stewardship; semantic contracts..

**Entities:** Source, KnowledgeAsset, Chunk, Entity, Relation, Citation, OntologyTerm.

**Services:** Metadata catalog; ingestion pipeline; vector/search index; graph store; ontology service; retrieval/reranking; citation resolver..

**Controls:** Source authority, lineage and access labels travel with content; retrieval filters before model exposure; graph relationships have provenance and stewardship.

**Acceptance tests:** Groundedness; retrieval precision/recall; citation validity; freshness; ontology coverage; provenance completeness..

**Service contract:** Semantic services complement—not replace—domain-owned definitions and source systems.

## Data & Integration Fabric

**Intent:** Connects products and enterprise systems through governed APIs, events, connectors and data products.

**Capabilities:** API management; event backbone; connector lifecycle; schema registry; data contracts; CDC/sync; reconciliation; semantic adapters..

**Entities:** APIContract, EventSchema, Connector, DataProduct, SyncJob, IntegrationPolicy.

**Services:** API gateway; event broker; connector framework; schema registry; integration runtime; data product catalog..

**Controls:** Every connector has owner, scope, data classification and lifecycle; events are versioned and deduplicated; mutations use idempotency and authorization.

**Acceptance tests:** Connector availability; event lag; schema compatibility; reconciliation errors; contract adoption..

**Service contract:** Integration contracts must be stable and product-independent.

## Model & Inference Services

**Intent:** Provides safe, observable and cost-aware access to approved models and inference endpoints.

**Capabilities:** Model catalog; routing; provider abstraction; quotas; fallback; prompt/template registry; safety filters; residency and retention controls..

**Entities:** ModelEndpoint, ModelVersion, PromptTemplate, RoutePolicy, Usage, ModelApproval.

**Services:** Model gateway; registry; routing engine; quota manager; response filters; provider adapters; model evaluation integration..

**Controls:** Approved use and data handling are explicit; provider egress is controlled; fallback cannot weaken safety or residency constraints; prompt assets are versioned.

**Acceptance tests:** Model availability; latency; quality by workload; fallback rate; cost per outcome; policy violations..

**Service contract:** Model portability is constrained by evaluated capability and data-handling contracts.

## Platform Engineering & Delivery

**Intent:** Provides repeatable, secure infrastructure and delivery paths for foundation services and product workloads.

**Capabilities:** Landing zones; IaC; CI/CD; runtime templates; artifact signing; SBOM/provenance; environment promotion; secrets; sandbox; policy-as-code..

**Entities:** Environment, Build, Artifact, Release, Deployment, Pipeline, Attestation.

**Services:** Terraform modules; CI/CD templates; artifact registry; deployment controllers; secrets broker; policy checks; developer portal..

**Controls:** Immutable artifacts; environment separation; least privilege; signed provenance; automated controls; rollback-ready deployments.

**Acceptance tests:** Deployment frequency; lead time; change failure rate; drift; supply-chain findings; golden-path adoption..

**Service contract:** Paved roads accelerate delivery without bypassing enterprise control requirements.

## Evaluation, Observability & AgentOps

**Intent:** Measures agent quality, safety, reliability and operational health continuously from development through retirement.

**Capabilities:** Offline/online evaluation; golden datasets; red-team; traces; logs; metrics; SLOs; drift; incident response; rollback; fleet health..

**Entities:** EvalSuite, EvalRun, Trace, Metric, SLO, Incident, ReleaseEvidence.

**Services:** Evaluation harness; telemetry pipeline; trace store; dashboard; alerting; incident integration; release gate service..

**Controls:** Evidence is reproducible and version-linked; sensitive payloads redacted; release gates risk-tiered; rollback and kill-switch tested.

**Acceptance tests:** Eval coverage; SLO; MTTR; trace completeness; drift detection; escaped defect rate..

**Service contract:** A successful demo is not production evidence; evaluation and operations are continuous.

## Human-Agent Operating Model

**Intent:** Defines accountable human roles, review workflows and escalation boundaries for human-agent collaboration.

**Capabilities:** Role design; approval queues; exception handling; escalation; override; workforce enablement; accountability; operating procedures..

**Entities:** Reviewer, QueueItem, Escalation, Override, RACI, AccountabilityRecord.

**Services:** Approval workbench; queue manager; escalation service; policy role mapping; training and enablement..

**Controls:** Named accountable owner for every production agent; approvals are informed and specific; override and appeal paths exist; no accountability laundering.

**Acceptance tests:** Approval turnaround; override rate; escalation resolution; training coverage; reviewer workload..

**Service contract:** Human oversight must be meaningful, timely and matched to action risk.

## Value Intelligence & FinOps

**Intent:** Links consumption to business outcomes and enables transparent economic optimization.

**Capabilities:** Usage metering; cost allocation; budgets; forecasts; KPI trees; value baseline; benefits realization; unit economics; optimization..

**Entities:** CostRecord, Budget, KPI, Baseline, Benefit, ValueCase, AllocationRule.

**Services:** Usage collector; cost ledger; allocation engine; KPI catalog; benefits ledger; budget integration; dashboards..

**Controls:** Allocation methods are transparent; realized and estimated benefits are distinct; budgets and quotas enforced; privacy-preserving aggregation.

**Acceptance tests:** Cost per successful task; benefit realization; budget variance; allocation coverage; unit cost trend..

**Service contract:** Optimize risk-adjusted cost per verified outcome, not tokens in isolation.

## Experience & Product Enablement

**Intent:** Makes shared capabilities consumable through coherent interfaces, SDKs, templates and self-service.

**Capabilities:** Developer portal; SDKs; APIs; CLI; UI components; product workspaces; accessibility; onboarding; product analytics..

**Entities:** DeveloperProduct, Workspace, SDKRelease, Template, Onboarding, UXPattern.

**Services:** Portal; SDK/CLI; component library; onboarding workflow; API docs; template catalog; feedback telemetry..

**Controls:** Consistent UX; accessibility; tenant-aware interfaces; secure sessions; product-specific customization without duplicating controls.

**Acceptance tests:** Time to first run; onboarding completion; SDK adoption; developer satisfaction; accessibility compliance..

**Service contract:** The experience layer exposes capabilities; it does not become an alternate authorization system.

## Lifecycle & Configuration Management

**Intent:** Controls configuration and version transitions across agents, policies, models, tools and environments.

**Capabilities:** Configuration registry; feature flags; compatibility; version promotion; policy/model/agent change management; deprecation; retention; retirement..

**Entities:** ConfigurationSet, FeatureFlag, CompatibilityMatrix, Promotion, Deprecation, RetirementRecord.

**Services:** Config service; feature-flag manager; version resolver; release controller; compatibility checker; retirement workflow..

**Controls:** Changes are attributable and reversible; breaking changes require migration; sensitive config is not stored as plaintext; retirement includes data and credential cleanup.

**Acceptance tests:** Configuration drift; rollback success; deprecated asset age; compatibility failures; change audit coverage..

**Service contract:** Treat configuration and policy as versioned production artifacts.
