# I11 · Healthcare and hospitals

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Hospital administration

**Decision to resolve** — Does the allocation match the authorized charge?

Admissions officer → Claims reviewer · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I11.01 · Encounter registration](01-Encounter-registration.md) | Link outpatient or inpatient administrative episode | [M29.02 · Tickets and SLAs](../../Service/Tickets-and-SLAs.md) · [M37.01 · Delegated access](../../Portals/Delegated-access.md) |
| [I11.02 · Charge authorization](02-Charge-authorization.md) | Check approved administrative charge | [M05.01 · Attachments and versions](../../Documents/Attachments-and-versions.md) · [M18.06 · Customer invoicing](../../Sales/Customer-invoicing.md) |
| [I11.03 · Claim remittance](03-Claim-remittance.md) | Apply confirmed payer and patient allocations | [M08.03 · Receivables](../../Accounts/Receivables.md) · [M10.08 · Customer receipts and unapplied cash](../../Treasury/Customer-receipts-and-unapplied-cash.md) |

**Additional workflow** — [Overlapping payer replies](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Encounter registration**, **Charge authorization** and **Claim remittance**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Unmatched remittances, disputed claims. Start with [Remittance completion](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A rejected claim must not generate a duplicate patient invoice or publish restricted encounter details.
- **Related cross-module example** — [V2 journey 20](../../V2/20-Case-to-resolution.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).

## Earlier pilot brief

[All industries](../README.md) · [Sri Lanka checks](../../Sri-Lanka/README.md)

### Proposed modules

[Service](../../Service/README.md) · [Inventory](../../Inventory/README.md) · [Procurement](../../Procurement/README.md) · [Accounts](../../Accounts/README.md)

### Additional requirements

Administrative appointments, payer authorizations, charge capture, claims and restricted stores.

### Pilot workflow

Book → verify coverage → record authorized charge → submit claim → reconcile.

### Acceptance test

Split payer and patient balances without double billing. Keep clinical records outside this administrative scope.
