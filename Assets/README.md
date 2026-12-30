# M12 · Fixed assets and leases

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Asset custodian / accountant

**Practical example** — [Component replacement](Field-Guide.md)

## Functional scope

Capital projects, asset tags, components, depreciation books, leases, transfers, impairment and disposal.

## Main workflow

Acquire → capitalize → assign → depreciate → verify → dispose.

## Data and interfaces

- Key business fields include asset tag, book, in-service date, cost, life, residual, custodian.
- Coordinate with [Accounts](../Accounts/README.md), [Procurement](../Procurement/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Asset register, depreciation schedule, disposal gains.

## Acceptance scenario M12-01

A second monthly run cannot depreciate the same asset book twice.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M12.01 | [Capitalization and asset register](Capitalization-and-asset-register.md) | `asset`, `capital_cost`, `asset_location` | Asset accountant → Controller |
| M12.02 | [Depreciation books](Depreciation-books.md) | `asset_book`, `depreciation` | Asset accountant → Controller |
| M12.03 | [Custody and verification](Custody-and-verification.md) | `asset_transfer`, `asset_check` | Asset custodian → Asset manager |
| M12.04 | [Leases](Leases.md) | `lease`, `lease_payment` | Lease accountant → Controller |
| M12.05 | [Impairment and disposal](Impairment-and-disposal.md) | `asset_event`, `asset_adjustment` | Asset accountant → Controller |
| M12.06 | [Physical inventory and missing assets](Physical-inventory-and-missing-assets.md) | `asset_survey`, `survey_scan` | Asset verifier → Asset manager |
