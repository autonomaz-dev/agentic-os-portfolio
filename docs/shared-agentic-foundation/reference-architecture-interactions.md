# Reference Architecture — Interaction and Sequence Patterns
Version 1.0 | Logical interactions and control flow

## 1. Standard request path

1. A user, upstream system or trusted agent invokes a Functional OS experience/API.
2. The ingress layer authenticates the principal and resolves tenant and workload identity.
3. The Functional OS resolves business purpose, domain scope and requested operation.
4. Context services retrieve permitted knowledge/data and attach source provenance.
5. The agent runtime executes a bounded plan using approved models and registered tools.
6. Each proposed action is evaluated by policy using identity, purpose, resource, action, risk and context.
7. If required, the approval service obtains explicit, time-bound human authorization.
8. The execution plane invokes the tool or system-of-record API with delegated, scoped authority.
9. The Functional OS verifies the post-condition and handles compensation or escalation if needed.
10. Audit, traces, evaluation evidence, cost and outcome events are recorded.

## 2. Sequence diagram (logical)

```mermaid
sequenceDiagram
  autonumber
  actor Human
  participant OS as Functional OS
  participant IAM as Identity/Tenant
  participant Ctx as Context & Knowledge
  participant Run as Agent Runtime
  participant Pol as Policy Engine
  participant Appr as Approval Service
  participant Tool as Domain Tool / System of Record
  participant Obs as Audit & AgentOps
  Human->>OS: Request business outcome
  OS->>IAM: Authenticate and resolve tenant
  IAM-->>OS: Principal, scopes, identity context
  OS->>Ctx: Retrieve purpose-scoped context
  Ctx-->>OS: Context with ACL and provenance
  OS->>Run: Invoke bounded agent/workflow
  Run->>Pol: Evaluate proposed action
  Pol-->>Run: Permit / deny / require approval
  opt Approval required
    Run->>Appr: Request action-bound approval
    Appr-->>Run: Approved / rejected / expired
  end
  Run->>Tool: Execute scoped, authorized action
  Tool-->>Run: Result and resource version
  Run->>Tool: Verify post-condition if needed
  Run->>Obs: Emit trace, decision and audit evidence
  OS-->>Human: Outcome, evidence and next steps
```

## 3. Policy decision inputs

A policy decision should evaluate at least:
- Authenticated subject and agent identity.
- Tenant, business unit and domain scope.
- Purpose and requested operation.
- Target resource and data classification.
- Requested action, impact and reversibility.
- Delegation chain, credential scope and expiry.
- Workflow state and prior approvals.
- Environment, risk posture and applicable regulatory/control obligations.

Policy outcomes should be explicit: PERMIT, DENY, REQUIRE_APPROVAL or STEP_UP_AUTHENTICATION. A policy decision must be auditable and versioned.

## 4. Tool execution contract

Tool calls should use:
- A registered tool identifier and version.
- Explicit input schema and output schema.
- Authenticated caller and delegated authority context.
- Narrow resource/action scopes and short-lived credentials.
- Idempotency key for retryable mutations.
- Timeout, retry budget and rate limits.
- Correlation and causation identifiers.
- Result status, resource version and evidence reference.

Never let an agent construct arbitrary credentials or bypass the policy enforcement point.

## 5. Human approval pattern

Approval is required when the policy/risk model says an action is consequential, irreversible, externally visible, financially material, privacy-sensitive or outside the agent's bounded authority.

Approval must bind to the exact action, target, parameters, requester, approver, policy version and expiry. Material changes to the action invalidate the prior approval. Rejection, expiry and cancellation are first-class workflow states.

## 6. Failure and recovery patterns

| Failure | Expected behavior |
|---|---|
| Identity or tenant resolution fails | Fail closed; do not proceed with inferred identity |
| Context source unavailable | Apply documented degraded mode or stop; never silently widen retrieval |
| Policy service unavailable | Deny consequential action; queue safe read-only work only if policy permits |
| Approval rejected or expired | Do not execute; record outcome and return to workflow owner |
| Tool timeout | Query operation status before retrying a mutation |
| Duplicate delivery | Enforce idempotency and deduplication |
| Partial multi-step workflow | Use saga/compensation or explicit human recovery |
| Model/provider unavailable | Route to approved fallback within policy and quality constraints |
| Evaluation threshold fails | Block promotion or reduce autonomy pending review |

## 7. Event patterns

Use events for durable state changes and asynchronous cross-boundary collaboration. Event envelopes include event ID/type, schema version, tenant, aggregate, actor, occurred-at time, correlation/causation IDs, classification, source and trace context. Consumers must be idempotent and validate authorization before processing sensitive payloads.

## 8. Autonomy and control

Suggested autonomy progression:
- A0 Observe: collect and summarize permitted signals.
- A1 Recommend: propose options with evidence.
- A2 Prepare: prepare artifacts or actions for human review.
- A3 Bounded execute: execute reversible, pre-authorized actions.
- A4 Approved orchestration: coordinate approved multi-step workflows.
- A5 Adaptive autonomy: adapt within separately approved policies, continuous assurance and explicit kill switches.

New agents should begin at A1/A2. Promotion requires evidence from evaluation, security review, operational readiness and accountable owner approval.
