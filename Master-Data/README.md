# M03 · Organization and master records

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Data steward / company controller

**Practical example** — [Duplicate records](Field-Guide.md)

## Functional scope

Companies, branches, cost centres, parties, products, variants, units, calendars, price lists, exchange rates.

## Main workflow

Stage import → validate → deduplicate → approve → publish → retire.

## Data and interfaces

- Key business fields include company code, party roles, registration profile, SKU, base unit, conversion version.
- Coordinate with [Identity](../Identity/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Duplicate parties, invalid conversions, inactive references.

## Acceptance scenario M03-01

Changing a carton from 12 to 10 pieces preserves all prior movement quantities.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M03.01 | [Companies and branches](Companies-and-branches.md) | `company`, `branch`, `company_registration` | Company administrator → Controller |
| M03.02 | [Cost centres](Cost-centres.md) | `cost_centre`, `centre_allocation` | Finance planner → Controller |
| M03.03 | [Parties and addresses](Parties-and-addresses.md) | `party`, `party_address`, `party_role` | Data steward → Finance manager |
| M03.04 | [Products and variants](Products-and-variants.md) | `product`, `variant` | Product steward → Inventory manager |
| M03.05 | [Units and conversions](Units-and-conversions.md) | `unit`, `conversion` | Product steward → Inventory manager |
| M03.06 | [Calendars and holidays](Calendars-and-holidays.md) | `calendar`, `calendar_day`, `work_pattern` | HR planner → HR manager |
| M03.07 | [Pricing and currencies](Pricing-and-currencies.md) | `price_list`, `price_band` | Pricing officer → Sales manager |
| M03.08 | [Exchange rates](Exchange-rates.md) | `fx_series`, `fx_quote` | Treasury analyst → Controller |
| M03.09 | [Custom fields and numbering](Custom-fields-and-numbering.md) | `record_profile`, `field_definition` | Application administrator → Process owner |
| M03.10 | [Document sequences](Document-sequences.md) | `number_series`, `number_issue` | Company administrator → Controller |
| M03.11 | [Duplicate resolution and stewardship](Duplicate-resolution-and-stewardship.md) | `merge_case`, `merge_alias` | Data steward → Independent data owner |
