# I53 · Vehicle fleets

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Vehicle economics

**Decision to resolve** — Is eligible distance positive and complete?

Fleet officer → Transport controller · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I53.01 · Vehicle availability](01-Vehicle-availability.md) | Confirm eligible planned usage | [M24.01 · Vehicle register](../../Transport/Vehicle-register.md) · [M24.02 · Driver qualifications](../../Transport/Driver-qualifications.md) |
| [I53.02 · Trip log](02-Trip-log.md) | Validate consecutive meter readings | [M24.04 · Trips and load manifests](../../Transport/Trips-and-load-manifests.md) · [M24.06 · Fuel and operating costs](../../Transport/Fuel-and-operating-costs.md) |
| [I53.03 · Cost comparison](03-Cost-comparison.md) | Compute weighted operating cost | [M25.02 · Preventive schedules](../../Maintenance/Preventive-schedules.md) · [M32.01 · Metrics and models](../../Reporting/Metrics-and-models.md) |

**Additional workflow** — [Replacement vehicle](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Vehicle availability**, **Trip log** and **Cost comparison**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Cost per kilometre, excluded distance. Start with [Fleet availability](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A zero-distance repair cost must remain visible in the full cost report even when excluded from trip rates.
- **Related cross-module example** — [V2 journey 10](../../V2/10-Acquire-to-dispose.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
