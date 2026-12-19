# Autonomy, Safety and Control Principles

## Autonomy is risk-based
Set autonomy at the workflow/task level. General agent capability does not imply authorization to perform every action exposed by its tools.

| Tier | Behavior | Example control |
|---|---|---|
| A0 — Observe | Read, classify, summarize and monitor | Scoped read-only access |
| A1 — Recommend | Generate options or advice | Human makes decision |
| A2 — Prepare | Draft transactions, messages or changes | Approval before submission |
| A3 — Execute bounded actions | Perform approved, reversible low-risk actions | Policy checks, quotas, logs and rollback |
| A4 — Orchestrate controlled workflows | Coordinate multiple approved steps | Step-level controls, exceptions and supervision |
| A5 — Adaptive autonomy | Adapt within explicitly verified constraints | Continuous assurance, bounded action space and emergency stop |

These tiers are a portfolio convention and must map to each organization's risk taxonomy and legal obligations.

## Mandatory controls
- Strong workload and agent identity; no shared long-lived credentials.
- Least privilege and task-scoped authorization.
- Explicit tool allowlists and parameter validation.
- Policy checks at the point of action, not only in prompts.
- Human approval for high-impact, regulated, irreversible or exceptional decisions.
- Separation of duties and dual control where required.
- Provenance for retrieved information and generated decisions.
- Audit of actor, agent, model/version, inputs, tools, policy outcomes and execution results.
- Prompt-injection and untrusted-content defenses.
- Data minimization, privacy and retention controls.
- Rate limits, budgets, circuit breakers, kill switch and rollback.
- Independent evaluation, adversarial testing and incident learning.

## Design rule
**Agents propose and coordinate; policy controls authorize; systems of record validate and persist; accountable humans retain decisions assigned to them.**
