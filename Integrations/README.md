# M33 · External systems

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Integration administrator / system owner

**Practical example** — [Uncertain outcomes](Field-Guide.md)

## Functional scope

API clients, webhooks, CSV mapping, bank adapters, clock devices, retries and dead letters.

## Main workflow

Authenticate → validate → deduplicate → process → acknowledge → reconcile.

## Data and interfaces

- Key business fields include client, tenant binding, external key, schema version, attempt, result.
- Coordinate with [Identity](../Identity/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Failed imports, duplicate events, queue age.

## Acceptance scenario M33-01

Reusing an idempotency key with a changed payload causes a conflict.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M33.01 | [API clients and scopes](API-clients-and-scopes.md) | `api_client`, `api_scope` | Integration developer → Security lead |
| M33.02 | [Webhooks and events](Webhooks-and-events.md) | `webhook`, `hook_attempt` | Integration developer → Integration owner |
| M33.03 | [CSV imports and mapping](CSV-imports-and-mapping.md) | `import_batch`, `import_row` | Import operator → Data steward |
| M33.04 | [Bank and clock adapters](Bank-and-clock-adapters.md) | `adapter`, `adapter_run` | Integration operator → Integration owner |
| M33.05 | [Retries and reconciliation](Retries-and-reconciliation.md) | `integration_job`, `job_attempt`, `message_receipt` | Integration operator → Integration owner |
| M33.06 | [Transactional outbox](Transactional-outbox.md) | `event_stream`, `outbox_event` | Integration operator → Integration owner |
| M33.07 | [Interface version changes](Interface-version-changes.md) | `interface_release`, `compatibility_test` | Integration analyst → Integration owner |
