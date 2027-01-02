# M04 · Approvals and tasks

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Process owner / alternate approver

**Practical example** — [Approval thresholds](Field-Guide.md)

## Functional scope

Approval matrices, inbox, escalations, delegations, reminders and exceptions.

## Main workflow

Submit → resolve policy → assign → approve or return → notify requester.

## Data and interfaces

- Key business fields include document revision, amount band, approver steps, deadline, decision.
- Coordinate with [Identity](../Identity/README.md), [Notifications](../Notifications/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Overdue approvals, override log, turnaround.

## Acceptance scenario M04-01

Editing bank details after approval invalidates the decision. A delegate cannot approve their own request.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M04.01 | [Approval policies](Approval-policies.md) | `approval_policy`, `approval_band` | Process designer → Process owner |
| M04.02 | [Approval inbox](Approval-inbox.md) | `approval_case`, `approval_task`, `approval_history` | Workflow coordinator → Assigned approver |
| M04.03 | [Delegation](Delegation.md) | `delegation`, `delegated_action` | Role holder → Department head |
| M04.04 | [Escalations and reminders](Escalations-and-reminders.md) | `escalation_rule`, `escalation_step` | Workflow coordinator → Process owner |
| M04.05 | [Exception handling and substitutes](Exception-handling-and-substitutes.md) | `process_exception`, `exception_step` | Process coordinator → Independent process owner |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Workflow))
    M04.01 Approval policies
    M04.02 Approval inbox
    M04.03 Delegation
    M04.04 Escalations and reminders
    M04.05 Exception handling and substitutes
```

### Related end-to-end journeys

- [85 · Prospect to quote](../V2/85-Prospect-to-quote.md)
- [X4 · Travel request to reimbursement](../V2/X4-Travel-request-to-reimbursement.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M04.01 · Approval policies](Approval-policies.md) | Process designer → Process owner | Define trigger | Publish policy |
| [UC-M04.02 · Approval inbox](Approval-inbox.md) | Workflow coordinator → Assigned approver | Submit revision | Notify source |
| [UC-M04.03 · Delegation](Delegation.md) | Role holder → Department head | Nominate deputy | Expire automatically |
| [UC-M04.04 · Escalations and reminders](Escalations-and-reminders.md) | Workflow coordinator → Process owner | Start business clock | Record resolution |
| [UC-M04.05 · Exception handling and substitutes](Exception-handling-and-substitutes.md) | Process coordinator → Independent process owner | Detect missing route | Resume original revision |
