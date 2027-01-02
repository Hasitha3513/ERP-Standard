# I35 · Jewellery

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Precious material custody

**Decision to resolve** — Is all issued metal accounted for?

Workshop issuer → Independent custodian · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I35.01 · Metal intake](01-Metal-intake.md) | Separate owned and customer materials | [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) · [M22.08 · Consignment ownership](../../Inventory/Consignment-ownership.md) |
| [I35.02 · Artisan issue](02-Artisan-issue.md) | Record signed custody by job | [M26.04 · Work orders and consumption](../../Manufacturing/Work-orders-and-consumption.md) · [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) |
| [I35.03 · Weight reconciliation](03-Weight-reconciliation.md) | Reconcile same-grade material before job closure | [M26.05 · Outputs and scrap](../../Manufacturing/Outputs-and-scrap.md) · [M22.06 · Physical counts](../../Inventory/Physical-counts.md) |

**Additional workflow** — [Customer stone custody](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Metal intake**, **Artisan issue** and **Weight reconciliation**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Unexplained grams, metal out on custody. Start with [Custody variance rate](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A discrepancy cannot be silently converted into a sale or approved loss.
- **Related cross-module example** — [V2 journey 90](../../V2/90-Record-to-report.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
