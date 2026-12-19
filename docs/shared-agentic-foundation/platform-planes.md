# Shared Agentic Foundation — Platform Plane Architecture

Version 1.0

The foundation is decomposed into six logical planes. They are responsibility boundaries, not mandatory network or deployment tiers. A plane can be centrally operated, regionally deployed, federated or embedded behind the same contracts.

## Experience Plane

**Purpose:** Developer and operator interaction layer. Developer portal, SDKs, product workspaces, approval consoles, operational workbenches and golden paths.

**Consumers:** Product teams, platform engineers, business operators, approvers, support teams.

**Responsibilities:** Onboarding; catalog discovery; agent/workflow configuration; human review; approvals; exception handling; product analytics; developer self-service.

**Services:** Product workspace; developer portal; SDK and CLI; approval inbox; operations console; template catalog; API documentation.

**Controls:** SSO and role-aware UX; accessible interfaces; tenant-aware navigation; immutable approval context; separation of duties; secure session management.

**Measures:** Onboarding time; golden-path adoption; approval latency; task completion; operator satisfaction; accessibility conformance.

**Boundary:** The experience plane is the human-facing control surface, not the policy authority. It calls control-plane APIs and displays decisions and evidence; it cannot grant privileges by hiding or showing UI controls.

## Control Plane

**Purpose:** Identity, policy and lifecycle authority. Centralizes identity resolution, tenant boundaries, registries, policy decisions, approvals, quotas, configuration and lifecycle governance.

**Consumers:** Security and IAM teams, platform product team, architecture, risk, product owners.

**Responsibilities:** Authenticate; resolve effective identity and scope; register/version assets; evaluate policy; issue approvals; manage quotas; configure runtime; revoke and retire assets.

**Services:** Identity broker; tenant resolver; agent/tool/model registry; policy PDP; policy enforcement adapters; approval service; quota manager; configuration registry; lifecycle manager.

**Controls:** Least privilege; short-lived delegated credentials; policy-as-code; approval bound to exact payload; separation of duties; tamper-evident decisions; fail-closed enforcement.

**Measures:** Policy decision latency; identity resolution success; revocation propagation; registry completeness; approval integrity; policy coverage.

**Boundary:** The control plane determines what may happen. It does not perform business actions itself; execution plane components enforce its decisions at the point of action.

## Execution Plane

**Purpose:** Agent runtime and governed action execution. Runs agents and durable workflows with controlled model access, tool invocation, delegation, isolation, verification and recovery.

**Consumers:** Agent engineers, runtime/platform teams, product services, SRE.

**Responsibilities:** Start runs; plan and delegate; checkpoint state; invoke models; validate tool proposals; execute bounded actions; retry/compensate; verify outcomes.

**Services:** Agent runtime/supervisor; durable workflow engine; model gateway; MCP/tool gateway; A2A gateway; isolated executor; connector adapters; state manager.

**Controls:** Per-run identity and scope; sandboxing; egress restrictions; tool schema validation; idempotency; action-level authorization; bounded retries; kill switches.

**Measures:** Run success; p95/p99 execution latency; recovery success; tool failure rate; unauthorized action denial; cost per successful run.

**Boundary:** The runtime is not trusted simply because it is registered. Every run and every consequential tool invocation is authorized independently.

## Knowledge & Data Plane

**Purpose:** Authorized enterprise context and integration. Makes enterprise data, knowledge, semantics, memory and integration capabilities discoverable and usable under source-system entitlements.

**Consumers:** Data owners, knowledge stewards, product teams, data platform and integration teams.

**Responsibilities:** Discover sources; classify; ingest; normalize; index; resolve semantics; retrieve with ACLs; assemble context; manage memory; publish APIs/events.

**Services:** Connector framework; data product catalog; event backbone; API fabric; metadata catalog; vector/search; graph; ontology; context builder; memory service.

**Controls:** Authorization before retrieval; tenant/client partitioning; provenance and citation; data minimization; retention/deletion; residency; memory scope; source-of-record preservation.

**Measures:** Retrieval precision/recall; freshness; provenance coverage; unauthorized retrieval tests; connector reliability; data product adoption.

**Boundary:** The plane provides authorized evidence, not a new system of record. Product domains remain authoritative for business transactions and domain workflow state.

## Assurance Plane

**Purpose:** Continuous quality, safety and operational control. Supplies evaluation, telemetry, audit, security detection, release assurance, incident management and fleet health.

**Consumers:** Risk, security, audit, SRE, QA/evaluation, platform and product owners.

**Responsibilities:** Evaluate offline/online; red-team; gate releases; trace runs; detect drift; monitor SLOs; investigate incidents; revoke/rollback; retain evidence.

**Services:** Evaluation harness; policy test suite; trace pipeline; metrics/logs; audit ledger; security analytics; incident tooling; release gates; fleet dashboards.

**Controls:** Independent assurance; sensitive payload redaction; evidence integrity; risk-based thresholds; reproducible evaluations; least-privilege audit access.

**Measures:** Eval gate pass rate; incident MTTR; SLO attainment; trace completeness; drift detection lead time; escaped critical defects.

**Boundary:** Assurance evidence informs promotion and autonomy decisions. It must be independently inspectable and must not be generated solely by the agent under evaluation.

## Value Plane

**Purpose:** Outcome measurement and economic intelligence. Connects platform consumption and workflow performance to business value, unit economics, budgets and optimization decisions.

**Consumers:** Business sponsors, finance, product/value owners, FinOps and platform teams.

**Responsibilities:** Define baselines; map KPI trees; attribute usage/cost; forecast; allocate shared costs; measure benefits; optimize routing and workflow economics.

**Services:** Usage meter; cost ledger; allocation engine; budget/quota integration; KPI catalog; value ledger; benefits dashboard; forecasting.

**Controls:** Transparent allocation; auditable assumptions; separate realized vs estimated benefits; privacy-safe aggregation; budget guardrails.

**Measures:** Cost per successful task; benefit realization; ROI/payback; human minutes saved; cost allocation coverage; budget variance.

**Boundary:** Value is measured at product/workflow outcome level, not inferred from model-token reduction or agent activity volume.
