# M01 · Tenant administration

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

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

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Platform))
    M01.01 Tenant provisioning
    M01.02 Module entitlements
    M01.03 Support access
    M01.04 Suspension and exit
    M01.05 Configuration releases and rollback
```

### Related end-to-end journeys

- [99 · Administer to operate](../V2/99-Administer-to-operate.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M01.01 · Tenant provisioning](Tenant-provisioning.md) | Provider operator → Tenant owner | Verify owner domain | Send activation invite |
| [UC-M01.02 · Module entitlements](Module-entitlements.md) | Subscription administrator → Provider manager | Select plan revision | Activate grants |
| [UC-M01.03 · Support access](Support-access.md) | Support lead → Tenant owner | Record ticket | Revoke session |
| [UC-M01.04 · Suspension and exit](Suspension-and-exit.md) | Provider operator → Tenant owner | Validate requester | Schedule purge |
| [UC-M01.05 · Configuration releases and rollback](Configuration-releases-and-rollback.md) | Platform operator → Change reviewer | Prepare isolated preview | Restore compatible settings if needed |
