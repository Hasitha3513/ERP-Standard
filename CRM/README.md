# M17 · Customer relationships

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
