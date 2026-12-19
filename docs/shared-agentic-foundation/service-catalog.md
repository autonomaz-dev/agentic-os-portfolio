# Shared Agentic Foundation — Service Catalog
Version 1.0 | Logical service catalog and contract baseline

## 1. Purpose and principles
This catalog translates foundation capabilities into reusable logical services. It is technology-neutral: implementations may vary while preserving contracts, controls and service objectives.
- Capability describes the stable what; service defines a governed how interface.
- Shared services are productized, versioned, observable and owned.
- Functional OS products own domain behavior and authoritative business data.
- Every service enforces tenant, identity, purpose and policy context.
- Retrieval permission and action permission are separate checks.
- APIs and events carry correlation, causation, schema version and classification.
- Reuse is justified by common need, risk reduction or economics—not centralization by default.

## 2. Logical service catalog
| Service ID | Service | Capability | Plane | Consumers | Contract / interface | Key controls |
|---|---|---|---|---|---|---|
| SAF-IAM-01 | Identity & Tenant Resolution | Trust, Identity & Security | Control | All Functional OS | OIDC/OAuth2, SCIM, identity context API | Tenant isolation, federation, short-lived credentials |
| SAF-POL-02 | Policy Decision & Enforcement | Trust, Identity & Security | Control | All Functional OS | Policy decision API, policy-as-code bundle | Deny by default, versioned policy, decision evidence |
| SAF-REG-03 | Agent & Capability Registry | Agent Engineering & Runtime | Control | All Functional OS | Registry API, signed manifests | Ownership, version, provenance, lifecycle |
| SAF-LCM-04 | Lifecycle & Configuration | Platform Engineering; Agent Runtime | Control | All Functional OS | Configuration API, lifecycle events | Approved promotion, compatibility, rollback |
| SAF-APR-05 | Human Approval & Delegation | Trust, Identity & Security | Control | Consequential workflows | Approval API, delegated authority token | Action-bound approval, expiry, separation of duties |
| SAF-RUN-06 | Agent Runtime | Agent Engineering & Runtime | Execution | All Functional OS | Runtime invocation API, run events | Isolation, quotas, scoped credentials, idempotency |
| SAF-ORC-07 | Workflow Orchestration | Agent Runtime; Planning | Execution | Enterprise, Process, Research, Engineering OS | Workflow API, state/event contracts | Durable state, retries, compensation, timeout |
| SAF-MSH-08 | Agent Mesh Gateway | Agent Mesh & Interoperability | Execution | Multi-agent OS | A2A, MCP gateway, route API | Peer authentication, capability allowlists, egress control |
| SAF-CTX-09 | Context Assembly | Cognitive Architecture & Context Engineering | Execution / Knowledge | All Functional OS | Context API, context-pack schema | Purpose binding, provenance, minimization |
| SAF-MEM-10 | Scoped Memory | Memory & Context Services | Knowledge | Cognitive, Research, Knowledge, Enterprise OS | Memory API, lifecycle events | Tenant/domain scope, TTL, correction and deletion |
| SAF-KNW-11 | Knowledge & Semantic Services | Knowledge & Semantic Fabric | Knowledge | Research, Knowledge, Architecture, Decision OS | Search/retrieval API, graph query, ontology registry | ACL-aware retrieval, citation, provenance, freshness |
| SAF-DAT-12 | Data & Integration Gateway | Data, API & Integration Fabric | Knowledge / Execution | Data, Process, Enterprise and industry OS | API gateway, event broker, connector contracts | Schema validation, lineage, classification |
| SAF-MDL-13 | Model & Inference Gateway | Model & Inference Services | Execution | All Functional OS | Model invocation API, model catalog | Approved models, routing, quota, safety, fallback |
| SAF-PLT-14 | Platform Golden Paths | Platform Engineering & Developer Experience | Execution | Platform, Engineering and all OS teams | Templates, IaC modules, CI/CD workflows | Supply-chain controls, policy gates, signed artifacts |
| SAF-EVL-15 | Evaluation & Assurance | Evaluation, Observability & AgentOps | Assurance | All Functional OS | Evaluation API, test/evidence schema | Independent tests, release gates, risk thresholds |
| SAF-OBS-16 | Observability & Audit | Evaluation, Observability & AgentOps | Assurance | All Functional OS | OpenTelemetry-compatible telemetry, audit API | Tamper-evident audit, redaction, retention |
| SAF-SEC-17 | Security & Threat Services | Trust, Identity & Security Fabric | Control / Assurance | All Functional OS | Security posture API, threat/event feeds | Threat modeling, scanning, secrets, incident integration |
| SAF-RES-18 | Resilience & Recovery | AgentOps; Platform Engineering | Assurance | All Functional OS | Health API, recovery/runbook contracts | SLOs, backup/restore, failover, recovery tests |
| SAF-VAL-19 | Value & Cost Attribution | Value Architecture; Enterprise Economics | Value | Enterprise, Value, Product and Process OS | Cost/value ledger API, outcome events | Tenant/workflow/agent attribution, baseline evidence |
| SAF-DEV-20 | Developer & Product Experience | Product Management; Platform Engineering | Experience | Functional OS product teams | SDKs, portal, templates, UX components | Accessibility, version support, usage telemetry |

## 3. Standard service contract
Every production service publishes:
- Service ID, purpose, capability owner, service owner and consumers.
- Supported and prohibited use cases; API/event schemas; version and deprecation policy.
- Authentication, authorization, tenant and purpose requirements.
- Data classification, retention, residency and privacy requirements.
- SLOs for availability, latency, throughput, freshness and recovery as applicable.
- Rate limits, quotas, cost model and support tier.
- Telemetry, audit events, error taxonomy and correlation requirements.
- Failure behavior, retries, idempotency, compensation and recovery.
- Threat model, policy controls, evidence obligations and lifecycle status.

## 4. Request context and event conventions
Request context should resolve tenant ID, authenticated principal and agent identity, purpose, business context, correlation and causation IDs, data classification, policy and delegation context, requested action and deadline. Caller-supplied context must be validated against authenticated identity and policy.

Every event should include event ID/type, schema version, tenant ID, aggregate ID, actor ID, timestamp, correlation and causation IDs, classification, source and trace context. Payloads must follow data minimization and access controls.

## 5. Ownership and support model
| Role | Accountability |
|---|---|
| Foundation capability owner | Capability roadmap, boundaries, standards and outcomes |
| Shared service product owner | Backlog, consumer experience, adoption and economics |
| Service engineering owner | Implementation, reliability, security and technical lifecycle |
| Functional OS product owner | Functional requirements, onboarding and domain outcomes |
| Domain data steward | Authoritative semantics, quality, lineage and permitted use |
| Security / risk / privacy | Control requirements, review and exception approval |
| Enterprise Architecture | Cross-domain boundaries, standards, reuse and architecture decisions |
| SRE / Operations | SLOs, incident response, resilience and operational readiness |

## 6. Service lifecycle
1. Discover repeatable cross-OS need and validate reuse.
2. Define capability owner, service owner, consumers and boundaries.
3. Contract API/event schemas, policy and SLO expectations.
4. Build secure reference implementation and golden path.
5. Assure functionality, security, resilience, evaluation and compliance.
6. Publish registry entry, documentation, SDKs, examples and support model.
7. Operate and monitor adoption, quality, cost, incidents and health.
8. Evolve compatibly; deprecate deliberately and migrate consumers.

## 7. Initial adoption sequence
- Wave 1 — Trust and control: identity/tenant, policy, registry, approval/delegation and audit.
- Wave 2 — Execution: runtime, orchestration, mesh gateway and context assembly.
- Wave 3 — Intelligence: memory, knowledge/semantic services, data/integration and model gateway.
- Wave 4 — Assurance and value: evaluation, observability, resilience and value/cost attribution.
- Wave 5 — Developer scale: golden paths, SDKs, product experience and self-service onboarding.

## 8. Service maturity
- S0 Concept: consumer need and owner identified.
- S1 Contracted: interface, policy, owner and service objectives defined.
- S2 Production-ready: secure implementation, telemetry, tests and runbooks.
- S3 Reusable: multiple Functional OS consumers, self-service onboarding and versioning.
- S4 Optimized: measured adoption, unit economics, continuous assurance and improvement.

## 9. Non-goals
This catalog does not prescribe a single cloud, model provider, agent framework, API gateway or event broker. It does not transfer ownership of functional workflows, domain data, product decisions or business outcomes to the Shared Agentic Foundation.