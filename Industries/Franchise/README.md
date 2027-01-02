# I40 · Franchise

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Franchise settlement

**Decision to resolve** — Is the declared base reconciled to agreed sales?

Outlet accountant → Franchise controller · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I40.01 · Agreement terms](01-Agreement-terms.md) | Confirm agreement effective at sale time | [M18.02 · Sales agreements](../../Sales/Sales-agreements.md) · [M03.03 · Parties and addresses](../../Master-Data/Parties-and-addresses.md) |
| [I40.02 · Sales declaration](02-Sales-declaration.md) | Match summarized outlet totals | [M19.02 · Scanning and checkout](../../POS/Scanning-and-checkout.md) · [M32.05 · Data lineage and quality](../../Reporting/Data-lineage-and-quality.md) |
| [I40.03 · Royalty statement](03-Royalty-statement.md) | Calculate agreed royalty and issue statement | [M38.03 · Recurring invoices and proration](../../Contract-Billing/Recurring-invoices-and-proration.md) · [M08.03 · Receivables](../../Accounts/Receivables.md) |

**Additional workflow** — [Territory transfer](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Agreement terms**, **Sales declaration** and **Royalty statement**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Royalty variance, undeclared outlets. Start with [Declaration completeness](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A late outlet return adjusts the original reporting period through a linked credit.
- **Related cross-module example** — [V2 journey X5](../../V2/X5-Agreement-to-recurring-revenue.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
