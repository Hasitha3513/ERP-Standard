# M06 · Communications

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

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

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Notifications))
    M06.01 Message templates
    M06.02 Delivery preferences
    M06.03 Dispatch and receipts
    M06.04 Delivery escalation and fallback
```

### Related end-to-end journeys

- [20 · Case to resolution](../V2/20-Case-to-resolution.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M06.01 · Message templates](Message-templates.md) | Communications editor → Communications lead | Define event | Publish |
| [UC-M06.02 · Delivery preferences](Delivery-preferences.md) | Communications officer → Privacy lead | Identify recipient | Apply latest choice |
| [UC-M06.03 · Dispatch and receipts](Dispatch-and-receipts.md) | Messaging operator → Communications lead | Resolve audience | Retry eligible failures |
| [UC-M06.04 · Delivery escalation and fallback](Delivery-escalation-and-fallback.md) | Communications officer → Privacy reviewer | Classify notice | Reconcile outcomes |
