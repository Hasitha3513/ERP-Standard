# M31 · Risk and governance

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Risk officer / auditor

**Practical example** — [Evidence review](Field-Guide.md)

## Functional scope

Risk register, policies, controls, incident log, safety checks, evidence, audits and remediation.

## Main workflow

Assess → assign → test → record finding → remediate → independently verify.

## Data and interfaces

- Key business fields include risk, owner, control, test date, finding, due date, evidence.
- Coordinate with [Workflow](../Workflow/README.md), [Documents](../Documents/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Overdue actions, residual risk, incident trends.

## Acceptance scenario M31-01

A control owner cannot independently close their own material audit finding.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M31.01 | [Risk and controls](Risk-and-controls.md) | `risk`, `control` | Risk analyst → Risk manager |
| M31.02 | [Policies and obligations](Policies-and-obligations.md) | `obligation`, `obligation_task` | Compliance officer → Compliance manager |
| M31.03 | [Incidents and safety](Incidents-and-safety.md) | `incident`, `incident_action` | Safety officer → Safety manager |
| M31.04 | [Audit and findings](Audit-and-findings.md) | `audit`, `audit_finding` | Auditor → Audit lead |
| M31.05 | [Privacy requests](Privacy-requests.md) | `privacy_request`, `privacy_action` | Privacy officer → Privacy lead |
| M31.06 | [Audit trail and evidence](Audit-trail-and-evidence.md) | `audit_stream`, `audit_event` | Audit custodian → Independent auditor |
| M31.07 | [Business continuity and recovery exercises](Business-continuity-and-recovery-exercises.md) | `continuity_plan`, `recovery_test` | Continuity coordinator → Risk manager |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Compliance))
    M31.01 Risk and controls
    M31.02 Policies and obligations
    M31.03 Incidents and safety
    M31.04 Audit and findings
    M31.05 Privacy requests
    M31.06 Audit trail and evidence
    M31.07 Business continuity and recovery exercises
```

### Related end-to-end journeys

- [99 · Administer to operate](../V2/99-Administer-to-operate.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M31.01 · Risk and controls](Risk-and-controls.md) | Risk analyst → Risk manager | Identify risk | Reassess residual risk |
| [UC-M31.02 · Policies and obligations](Policies-and-obligations.md) | Compliance officer → Compliance manager | Register obligation | Renew |
| [UC-M31.03 · Incidents and safety](Incidents-and-safety.md) | Safety officer → Safety manager | Record incident | Verify remediation |
| [UC-M31.04 · Audit and findings](Audit-and-findings.md) | Auditor → Audit lead | Plan sample | Independently retest |
| [UC-M31.05 · Privacy requests](Privacy-requests.md) | Privacy officer → Privacy lead | Verify requester | Record secure delivery |
| [UC-M31.06 · Audit trail and evidence](Audit-trail-and-evidence.md) | Audit custodian → Independent auditor | Classify business events | Release scoped evidence |
| [UC-M31.07 · Business continuity and recovery exercises](Business-continuity-and-recovery-exercises.md) | Continuity coordinator → Risk manager | Rank critical services | Assign improvements |
