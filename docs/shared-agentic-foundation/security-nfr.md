# Shared Agentic Foundation — Security, Trust & NFR Baseline
Version 1.0

## Threat model focus
Prompt injection and indirect instruction attacks; confused deputy/delegation abuse; cross-tenant leakage; overprivileged tools; credential theft; malicious or compromised agents; model/provider data exposure; memory poisoning; supply-chain compromise; unsafe code execution; approval replay; event spoofing; denial of service and cost exhaustion; audit tampering.

## Required controls
- Strong human, workload, service and agent identities; no shared generic agent credential.
- Short-lived delegated credentials; audience, tenant, purpose and scope restrictions.
- RBAC plus ABAC; authorization at retrieval and execution boundaries.
- Policy decision outside the model; enforcement at gateway/executor.
- Separate read/retrieval permissions from write/action permissions.
- Tool allowlists, schema validation, output validation, egress controls and sandboxing.
- Approval token binds exact arguments, resource, version, scope, actor and expiry; single use.
- Data classification, DLP, encryption, residency, retention and deletion propagation.
- Signed artifacts, dependency scanning, SBOM/provenance, image and runtime hardening.
- Memory provenance, scope, TTL, poisoning defenses and user correction/deletion.
- Tamper-evident audit, trace correlation and privileged admin monitoring.
- Rate limits, quotas, budgets, circuit breakers and kill switches.

## NFR baseline (targets to validate)
| Dimension | Baseline |
|---|---|
| Core control-plane availability | 99.9% monthly |
| Policy decision latency | p95 <100 ms for cached/local decisions |
| Metadata APIs | p95 <300 ms for common reads |
| Regional recovery | RPO ≤15 min; RTO ≤4 h, tier-dependent |
| Authorization | Fail closed for sensitive data and all consequential actions |
| Isolation | Tenant-aware identity, storage, cache, retrieval, memory and telemetry |
| Audit | Attributable and tamper-evident; retention by regulatory/client policy |
| Scale | Horizontal scale, quotas, workload isolation and load-tested capacity |
| Accessibility | WCAG 2.2 AA for human-facing control surfaces |
| Observability | Correlated traces, metrics, logs, evals, security and cost signals |
| Portability | Versioned contracts and documented exit/migration paths |

## Operational SLOs
Define separate SLOs for control-plane APIs, runtime execution, model-provider dependency, tool connectors and product workflows. Report availability and error budgets by tenant/product/risk tier. AI response latency is not conflated with core control-plane latency.

## Assurance gates
Threat model; architecture review; privacy/security review; tenant isolation tests; authorization tests; prompt-injection/red-team; tool abuse tests; approval replay tests; resilience/restore tests; evaluation thresholds; supply-chain checks; incident exercise; operational ownership.
