# Reference Architecture — Deployment and Operating Model
Version 1.0 | Deployment patterns, ownership and lifecycle

## 1. Logical architecture is not a deployment mandate

The reference architecture defines boundaries and contracts. A deployment may be centralized, federated or hybrid based on data residency, latency, regulatory requirements, tenant isolation, scale, availability and economics. Do not infer that each logical plane or service must be a separate cluster or microservice.

## 2. Deployment zones

A common deployment model uses:
- **Experience / ingress zone:** user applications, API gateway, identity federation and edge protection.
- **Control zone:** tenant resolution, policy, registry, configuration, approvals and lifecycle.
- **Execution zone:** agent runtime, orchestration, tool gateway, connectors and workload isolation.
- **Knowledge/data zone:** domain data products, retrieval, vector/graph indexes, memory and integration services.
- **Assurance zone:** telemetry, audit, evaluation, security analytics and incident integrations.
- **Systems-of-record zone:** authoritative business applications and databases owned by their respective domain teams.

These are trust and responsibility zones. They may map to separate accounts/projects/VPCs, namespaces, clusters or managed services depending on risk and scale.

## 3. Deployment patterns

### Pattern A — Shared multi-tenant foundation
Use when workloads have compatible residency, security and availability requirements. Enforce tenant isolation in identity, policy, data access, memory, quotas, logs and encryption boundaries.

### Pattern B — Dedicated tenant or regulated cell
Use when a tenant requires stronger isolation, dedicated keys, network boundaries, data residency or independent release windows. Reuse the same service contracts and automation.

### Pattern C — Federated regional foundation
Use when regional data boundaries, latency or regulatory controls require local execution. Keep global catalog and governance metadata separate from regionally constrained payloads and keys.

### Pattern D — Customer-hosted / BYOC execution
Use when customer-controlled network, data plane or runtime is required. The shared control and assurance contracts remain consistent while execution components run in a customer-managed environment. Define connectivity, identity federation, egress, telemetry and upgrade responsibilities explicitly.

## 4. Environment and release model

Separate development, test, staging and production trust boundaries. Promote immutable, signed artifacts through policy gates. Version agent manifests, tool schemas, prompts/configuration, workflow definitions, model routing policies and evaluation suites. Support canary or progressive rollout, rollback and compatibility windows.

## 5. Operating model

| Role | Accountability |
|---|---|
| Foundation product lead | Shared product strategy, roadmap, adoption and economics |
| Capability owner | Capability boundaries, standards and outcomes |
| Service owner | Service contract, SLO, lifecycle, support and consumer experience |
| Functional OS product owner | Domain product outcomes, backlog, workflows and user experience |
| Domain architect | Functional domain boundaries, integrations and design decisions |
| Data/knowledge steward | Semantics, source authority, quality, provenance and permitted use |
| Security/risk/privacy | Controls, threat model, risk acceptance and exceptions |
| SRE/platform operations | Reliability, capacity, incident, resilience and release operations |
| Business benefit owner | Baseline, target, benefit evidence and realization |

## 6. Service management

Each shared service publishes an owner, consumer contract, SLO, support tier, version policy, runbook, dependency map, cost model, security classification and lifecycle status. Consumers onboard through documented patterns and conformance tests.

## 7. Architecture governance

- Record material decisions as ADRs with context, alternatives, decision, consequences and review triggers.
- Use architecture reviews for trust boundaries, data movement, new shared-service candidates, autonomy increases and high-impact workflow changes.
- Manage exceptions with owner, rationale, compensating controls, expiry and review date.
- Track capability and service adoption, duplicate implementations, service health, cost per outcome and consumer satisfaction.
