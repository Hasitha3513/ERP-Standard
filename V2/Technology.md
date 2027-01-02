# Technology choices for a future ERP

[V2 index](README.md) · [Earlier deployment assumptions](../Design/Operations.md) · [Control algorithms](Controls.md)

This is a proposed technology profile for evaluation. Nothing in this guide provisions a service or selects a vendor for the customer. Select a supported release and verify compatibility at the time of implementation. A current version alone does not settle data residency, integration cost, local support or upgrade risk.

## Reference profile

| Concern | Candidate and primary reference | Pilot decision and evidence |
|---|---|---|
| Application | [ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/introduction-to-aspnet-core?view=aspnetcore-10.0) on [.NET 10 LTS](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) | Start with domain modules in one deployment and an independently scalable worker. Confirm the team's runtime support, hosting and patch ownership |
| Transactional records | [PostgreSQL supported releases](https://www.postgresql.org/support/versioning/), evaluate 19 with 18 as a compatibility option | Check managed hosting, accounting extensions, backups and driver support. Rehearse one-tenant recovery before selection |
| Isolation | [PostgreSQL row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) plus application authorization | Test ordinary and privileged paths, background jobs, reused connections, report exports and restore access. Protect files and caches separately |
| API agreements | [OpenAPI specification](https://spec.openapis.org/oas/latest.html), evaluate the 3.2 family | Check compatibility with validators, generated clients and gateways. Retain an earlier supported contract where an integration depends on it |
| Operations | [OpenTelemetry](https://opentelemetry.io/docs/) traces, metrics and logs | Trace a source request to a delayed worker outcome. Redact personal data and protect access to tenant identifiers. Keep audit evidence independently |
| User experience | Responsive web client with selective offline capability and [WCAG 2.2](https://www.w3.org/TR/WCAG22/) review | Test keyboard and screen-reader paths, Sinhala and Tamil text, barcode scanning, actual receipt printers, unreliable networks and device loss |

## Deployment and data boundaries

```mermaid
flowchart TB
    UI["Staff and partner applications"] -->|Authenticated request| Edge["Identity and scope checks"]
    Edge --> App["Business modules"]
    App -->|Local atomic decision| Core[("Business records and pending events")]
    App -->|Authorized attachment| Files[("Private document storage")]
    Core -->|Committed event| Worker["Background delivery"]
    Worker -->|Stable reference| External["Bank or channel"]
    External -->|Verified outcome| Edge
    Worker -->|Scoped updates| Read[("Reporting views")]
    Edge -->|Authorized report| Read
    App -->|Redacted diagnostics| Ops["Operational monitoring"]
    Worker -->|Delivery metrics| Ops
```

### When to increase complexity

- **Separate a service** when measured contention, independent deployment needs or an isolation obligation justify the extra failure modes. First document ownership, consistency delay, replay, failure responsibility and reconciliation.
- **Move analytics to a separate store** when reporting impairs operational work. Require a published cutoff, traceable transformations, branch filtering and reconciliation to authoritative totals.
- **Allow offline operations selectively.** A driver can capture a proof of delivery offline. A disconnected device cannot establish a current global credit limit, release bank payments or guarantee stock across all outlets. Keep uncertain actions visible.
- **Introduce AI selectively.** Candidate uses include document field suggestions, explanation of anomalies and search over authorized procedures. Preserve evidence and model revision. Compare against reviewed examples in each supported language. Never let a suggestion grant access, change a beneficiary, release a payment or determine a statutory deduction. Provide a manual path and a way to report incorrect results.

## Upgrade review

Record baseline runtime and dependency support dates, affected interfaces, representative old records, compatibility tests, performance comparison and rollback owner. Rehearse tenant-by-tenant enablement, a failed deployment and a rollback while older clients still have queued work. Reconcile transaction counts and balances before wider release. Do not replay settled instructions during recovery.
