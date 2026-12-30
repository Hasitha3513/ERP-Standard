# M04 · Approvals and tasks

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
