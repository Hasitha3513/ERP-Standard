# I31 · Oil and gas

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Bulk fuel custody

**Decision to resolve** — Are all quantities comparable and supported?

Terminal clerk → Inventory controller · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I31.01 · Storage register](01-Storage-register.md) | Identify authorized custody balances | [M22.08 · Consignment ownership](../../Inventory/Consignment-ownership.md) · [M25.01 · Equipment meters](../../Maintenance/Equipment-meters.md) |
| [I31.02 · Movement documents](02-Movement-documents.md) | Record externally verified commercial movements | [M22.04 · Transfers and transit](../../Inventory/Transfers-and-transit.md) · [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) |
| [I31.03 · Period balance](03-Period-balance.md) | Compare recorded and independently measured balances | [M22.06 · Physical counts](../../Inventory/Physical-counts.md) · [M31.04 · Audit and findings](../../Compliance/Audit-and-findings.md) |

**Additional workflow** — [Transfer in transit](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Storage register**, **Movement documents** and **Period balance**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Custody variance, unmatched transfers. Start with [Book-to-measurement gap](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — Quarantine incompatible measurements for specialist review. This model covers commercial records only.
- **Related cross-module example** — [V2 journey 90](../../V2/90-Record-to-report.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
