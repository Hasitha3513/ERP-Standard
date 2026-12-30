# M01 · Tenant administration

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — SaaS operator / tenant owner

**Practical example** — [Tenant onboarding](Field-Guide.md)

## Functional scope

Tenant registry, subscriptions, entitlements, usage limits, support grants.

## Main workflow

Verify owner → provision isolated workspace → invite admin → activate → suspend or export and retire.

## Data and interfaces

- Key business fields include tenant key, plan revision, enabled products, lifecycle state.
- Coordinate with [Identity](../Identity/README.md), [Billing](../Billing/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Active tenants, provisioning failures, usage by plan.

## Acceptance scenario M01-01

Failed provisioning leaves no usable partial workspace. Resume from the last successful step.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M01.01 | [Tenant provisioning](Tenant-provisioning.md) | `tenant`, `provision_step`, `tenant_locale` | Provider operator → Tenant owner |
| M01.02 | [Module entitlements](Module-entitlements.md) | `entitlement`, `quota` | Subscription administrator → Provider manager |
| M01.03 | [Support access](Support-access.md) | `support_grant`, `support_scope` | Support lead → Tenant owner |
| M01.04 | [Suspension and exit](Suspension-and-exit.md) | `tenant_exit`, `exit_artifact` | Provider operator → Tenant owner |
| M01.05 | [Configuration releases and rollback](Configuration-releases-and-rollback.md) | `config_release`, `config_change` | Platform operator → Change reviewer |
