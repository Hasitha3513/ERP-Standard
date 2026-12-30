# M06 · Communications

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Tenant administrator / recipient

**Practical example** — [Delivery outcomes](Field-Guide.md)

## Functional scope

In-app alerts, email, SMS, translated templates, preferences and delivery receipts.

## Main workflow

Resolve recipient → check preferences and access → queue → deliver → reconcile.

## Data and interfaces

- Key business fields include event ID, recipient, channel, template version, delivery state.
- Coordinate with [Identity](../Identity/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Failed deliveries, opt-outs, pending retries.

## Acceptance scenario M06-01

Retrying a provider callback does not send another payslip notification.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M06.01 | [Message templates](Message-templates.md) | `message_template`, `message_revision`, `message_binding` | Communications editor → Communications lead |
| M06.02 | [Delivery preferences](Delivery-preferences.md) | `preference`, `channel_choice`, `consent_history` | Communications officer → Privacy lead |
| M06.03 | [Dispatch and receipts](Dispatch-and-receipts.md) | `delivery_message`, `delivery_attempt` | Messaging operator → Communications lead |
| M06.04 | [Delivery escalation and fallback](Delivery-escalation-and-fallback.md) | `notice_policy`, `fallback_route` | Communications officer → Privacy reviewer |
