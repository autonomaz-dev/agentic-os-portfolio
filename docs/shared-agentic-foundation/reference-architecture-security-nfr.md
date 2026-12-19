# Reference Architecture — Security, Trust and NFR Baseline
Version 1.0 | Cross-cutting quality and control requirements

## 1. Security and trust model

Treat every agent as a workload identity, not as an implicitly trusted extension of its user. Every request must be attributable to a human, service or agent principal and bound to a tenant, purpose and policy context.

### Identity and authorization
- Federated human identity and workload identity; no shared static agent credentials.
- Tenant and domain isolation enforced server-side at every data and tool boundary.
- Least privilege, short-lived credentials and explicit delegation chains.
- Separate read/retrieval permissions from write/action permissions.
- Tool allowlists and resource-level authorization; no unrestricted shell or arbitrary network access by default.
- Secrets held in managed secret stores and never placed in prompts, logs or agent memory.

### Data and knowledge protection
- Classify data at source and preserve classification through context assembly, events, memory and logs.
- Apply source ACLs during retrieval, not only after generation.
- Record source IDs, timestamps, versions and provenance for retrieved evidence.
- Purpose limitation, minimization, retention, residency and deletion controls.
- Explicit memory scope by tenant, user, domain and purpose; no implicit cross-customer memory.
- Protect embeddings, indexes, caches and traces as data stores with access controls.

### Agent and model security
- Signed/versioned agent manifests, tool schemas and artifacts.
- Supply-chain scanning, provenance and controlled promotion.
- Prompt-injection and tool-output trust boundaries; treat retrieved content as untrusted input.
- Model allowlists, routing policy, data-use restrictions and output validation.
- Egress controls and sandboxed execution for tools and code.
- Threat model for agent-to-agent delegation, tool abuse, confused deputy and privilege escalation.

### Governance and human control
- Versioned policy-as-code and centralized decision evidence.
- Approval bound to exact action parameters, target, identity and expiry.
- Audit trails for plans, policy decisions, approvals, tool calls, data access and outcomes.
- Emergency stop/kill switch, revocation and incident response.
- Clear human owner for every agent and workflow; autonomy tier and allowed action envelope documented.

## 2. Non-functional requirements

| Dimension | Baseline requirement | Validation evidence |
|---|---|---|
| Availability | Define service-specific SLOs and dependency budgets; avoid one global target for all services | SLO dashboard, dependency map |
| Latency | Set p50/p95/p99 by interaction class; measure model, retrieval, policy and tool segments separately | Distributed traces |
| Throughput | Capacity and concurrency limits per tenant, model and tool | Load and quota tests |
| Scalability | Horizontal scale for stateless services; bounded queues and backpressure for async work | Scale and saturation tests |
| Resilience | Timeouts, retries with jitter, circuit breakers, idempotency, compensation and graceful degradation | Chaos and recovery tests |
| DR | Define RTO/RPO per data class and service tier; test restore and failover | DR exercise reports |
| Security | Zero-trust access, isolation, secrets management, encryption and continuous vulnerability management | Threat model, scan and pen-test evidence |
| Privacy | Purpose limitation, minimization, retention and deletion propagation | Privacy assessment and deletion tests |
| Auditability | Correlatable, tamper-evident evidence for material decisions and actions | Audit reconstruction exercise |
| Explainability | Expose evidence, source provenance, policy outcome and action summary appropriate to user role | Decision trace review |
| Interoperability | Versioned APIs/events, schema evolution and explicit protocol profiles | Contract tests |
| Portability | Keep provider-specific dependencies behind adapters where economically justified | Portability test |
| Maintainability | Ownership, runbooks, support tiers and lifecycle status for each service | Operational readiness review |
| Cost efficiency | Attribute inference, retrieval, tool and platform cost to tenant/product/workflow/agent | Unit economics report |
| Accessibility | Meet product accessibility requirements for human-facing experiences | Accessibility test |

Targets must be set by workload criticality and risk; this baseline intentionally does not invent universal numeric SLOs.

## 3. Assurance gates

- Design gate: threat model, data classification, domain owner and autonomy tier.
- Build gate: static analysis, dependency/container scanning, signed artifacts and contract tests.
- Agent gate: prompt/tool injection tests, retrieval ACL tests, tool authorization tests and evaluation suite.
- Release gate: quality thresholds, policy validation, rollback, runbooks and approval for autonomy tier.
- Operate gate: SLOs, drift, cost, incident signals, audit retention and periodic access review.

## 4. Minimum audit record

Record actor and delegated agent, tenant, purpose, workflow/run IDs, model and agent versions, context source references, policy bundle/version and decision, approval references, tool/resource/action, idempotency key, timestamps, result/post-condition, trace reference and cost/outcome references. Apply redaction and retention controls; do not store secrets or unnecessary raw sensitive content.

## 5. Operational autonomy safeguards

Every autonomous workflow must have a documented action envelope, maximum scope, rate/financial limits where applicable, expiration, escalation route, kill switch and rollback/compensation strategy. Increase autonomy only after measured quality, security and operational evidence.
