# M17 · Customer relationships

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Sales representative / sales manager

**Practical example** — [Lead ownership](Field-Guide.md)

## Functional scope

Campaigns, leads, contacts, activities, opportunities, pipeline and consent preferences.

## Main workflow

Capture → qualify → pursue → win and convert or record loss.

## Data and interfaces

- Key business fields include lead source, owner, stage, expected value, next action, preference.
- Coordinate with [Master-Data](../Master-Data/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Conversion, win rate, stale opportunities.

## Acceptance scenario M17-01

Converting a lead twice returns the same customer link.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M17.01 | [Campaigns and consent](Campaigns-and-consent.md) | `campaign`, `campaign_member` | Marketing officer → Marketing manager |
| M17.02 | [Leads and conversion](Leads-and-conversion.md) | `lead`, `qualification`, `lead_consent` | Sales representative → Sales manager |
| M17.03 | [Contacts and activities](Contacts-and-activities.md) | `contact`, `interaction` | Account executive → Sales manager |
| M17.04 | [Opportunities and pipeline](Opportunities-and-pipeline.md) | `opportunity`, `deal_stage` | Sales representative → Sales manager |
| M17.05 | [Territories and quotas](Territories-and-quotas.md) | `territory`, `quota_assignment` | Sales planner → Sales director |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((CRM))
    M17.01 Campaigns and consent
    M17.02 Leads and conversion
    M17.03 Contacts and activities
    M17.04 Opportunities and pipeline
    M17.05 Territories and quotas
```

### Related end-to-end journeys

- [65 · Order to cash](../V2/65-Order-to-cash.md)
- [85 · Prospect to quote](../V2/85-Prospect-to-quote.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M17.01 · Campaigns and consent](Campaigns-and-consent.md) | Marketing officer → Marketing manager | Select segment | Record responses |
| [UC-M17.02 · Leads and conversion](Leads-and-conversion.md) | Sales representative → Sales manager | Capture enquiry | Convert or disqualify |
| [UC-M17.03 · Contacts and activities](Contacts-and-activities.md) | Account executive → Sales manager | Verify contact | Complete or reschedule |
| [UC-M17.04 · Opportunities and pipeline](Opportunities-and-pipeline.md) | Sales representative → Sales manager | Estimate value | Mark won or lost |
| [UC-M17.05 · Territories and quotas](Territories-and-quotas.md) | Sales planner → Sales director | Group accounts | Review attainment |
