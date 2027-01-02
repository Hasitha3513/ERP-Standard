# I25 · Telecommunications

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Subscriber usage

**Decision to resolve** — Is every included event unique and eligible?

Service administrator → Billing controller · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I25.01 · Plan activation](01-Plan-activation.md) | Confirm the effective service window | [M38.01 · Customer service agreements](../../Contract-Billing/Customer-service-agreements.md) · [M33.01 · API clients and scopes](../../Integrations/API-clients-and-scopes.md) |
| [I25.02 · Usage mediation](02-Usage-mediation.md) | Normalize usage into the rated unit | [M38.02 · Usage and allowances](../../Contract-Billing/Usage-and-allowances.md) · [M33.05 · Retries and reconciliation](../../Integrations/Retries-and-reconciliation.md) |
| [I25.03 · Allowance rating](03-Allowance-rating.md) | Apply the selected plan to the period | [M38.03 · Recurring invoices and proration](../../Contract-Billing/Recurring-invoices-and-proration.md) · [M18.06 · Customer invoicing](../../Sales/Customer-invoicing.md) |

**Additional workflow** — [Plan change during a session](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Plan activation**, **Usage mediation** and **Allowance rating**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Unrated usage, disputed charges. Start with [Unrated event rate](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — An event received after invoice close enters a linked adjustment run.
- **Related cross-module example** — [V2 journey X5](../../V2/X5-Agreement-to-recurring-revenue.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
