# Shared Agentic Foundation
Version 1.0 · Portfolio architecture baseline

## Purpose
A reusable, governed enterprise capability platform that enables industry and functional Agentic OS products to be composed, deployed and operated without rebuilding identity, agent runtime, knowledge, integration, trust, observability and value capabilities.

The foundation is a **logical product/platform boundary**, not necessarily one monolithic deployment. Capabilities may be centrally provided, federated or embedded by domain teams, provided contracts, controls and evidence remain consistent.

## Design principles
1. Product teams own domain outcomes, workflows, domain data and user experience.
2. Shared platform owns reusable control-plane services, golden paths, contracts and fleet-wide visibility.
3. Systems of record remain authoritative; the foundation does not silently become a shadow ERP/CRM/HRIS.
4. Identity and authorization are enforced outside model prompts.
5. Agents are attributable identities with bounded, short-lived delegated authority.
6. Read and retrieval permissions are separate from action permissions.
7. Every consequential action is policy checked, auditable, idempotent where possible and recoverable.
8. Human accountability is explicit; autonomy is earned through evidence.
9. Use open interfaces where useful (OpenAPI, events, MCP, A2A, OpenTelemetry), without assuming products are interchangeable.
10. Measure business outcomes and cost-to-value, not just tokens, calls or agent counts.

## Architecture artifacts
- [Capability model](capability-model.md)
- [Domain model](domain-model.md)
- [Product requirements](PRD.md)
- [Technical specification](SPEC.md)
- [C4 architecture](C4.md)
- [Security, trust and NFRs](security-nfr.md)
- [Operating model and governance](operating-model.md)
- [Implementation roadmap](roadmap.md)

## Adoption model
Start with one product and one workflow. Consume essential shared controls first: identity, policy, scoped retrieval, tool gateway, audit, evaluation and operations. Add mesh federation, advanced memory, graph intelligence and adaptive optimization only when justified by measurable requirements.

## Reference architecture
The reference architecture is the implementation blueprint connecting Industry OS and Functional OS products to the Shared Agentic Foundation, governed agent execution, systems of record and value realization.

- [Reference Architecture HTML deep dive](../../html/architecture/shared-agentic-foundation/reference-architecture.html)
- [End-to-end Reference Architecture SVG](../../html/architecture/shared-agentic-foundation/enterprise-agentic-reference-architecture.svg)
- [Architecture overview](reference-architecture-overview.md)
- [Interaction and sequence patterns](reference-architecture-interactions.md)
- [Security, trust and NFR baseline](reference-architecture-security-nfr.md)
- [Deployment and operating model](reference-architecture-deployment.md)
- [Functional OS capability mapping](functional-os-capability-mapping.md)
- [Shared service catalog](service-catalog.md)
