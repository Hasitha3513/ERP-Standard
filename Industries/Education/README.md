# I10 · School education

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## School administration

**Decision to resolve** — Is the payer authorized for every selected balance?

School registrar → Principal · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I10.01 · Admissions](01-Admissions.md) | Confirm place and authorized guardian | [M03.03 · Parties and addresses](../../Master-Data/Parties-and-addresses.md) · [M37.01 · Delegated access](../../Portals/Delegated-access.md) |
| [I10.02 · Class and assessment](02-Class-and-assessment.md) | Record attendance and moderated marks | [M03.06 · Calendars and holidays](../../Master-Data/Calendars-and-holidays.md) · [M05.02 · Print templates](../../Documents/Print-templates.md) |
| [I10.03 · Fee allocation](03-Fee-allocation.md) | Allocate household receipts to named learners | [M08.03 · Receivables](../../Accounts/Receivables.md) · [M10.08 · Customer receipts and unapplied cash](../../Treasury/Customer-receipts-and-unapplied-cash.md) |

**Additional workflow** — [Mid-term withdrawal](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Admissions**, **Class and assessment** and **Fee allocation**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Attendance completeness, unpaid fees. Start with [Attendance rate](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — An unverified guardian cannot download attendance or financial statements.
- **Related cross-module example** — [V2 journey 65](../../V2/65-Order-to-cash.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).

## Earlier pilot brief

[All industries](../README.md) · [Sri Lanka checks](../../Sri-Lanka/README.md)

### Proposed modules

[CRM](../../CRM/README.md) · [Sales](../../Sales/README.md) · [HR](../../HR/README.md) · [Assets](../../Assets/README.md) · [Accounts](../../Accounts/README.md)

### Additional requirements

Admissions, cohorts, fee plans, concessions, attendance and library custody.

### Pilot workflow

Admit → enroll → assess fee → collect → issue receipt → withdraw or complete.

### Acceptance test

A concession revision preserves the original receipt and adjusts only the correct student balance.
