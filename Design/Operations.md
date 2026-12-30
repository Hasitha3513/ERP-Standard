# Integration and operations plan

## Application boundaries

Start with one deployable backend split by business ownership, a web client, a background worker, a relational database and private file storage. Keep the provider console separate. No framework or hosting vendor is selected. Only the owning module writes its tables. Use common transactions for tightly coupled inventory and ledger operations. Publish external side effects from a durable outbox after commit.

| Producer | Event and key | Consumer and control |
|---|---|---|
| Procurement | GoodsAccepted by receipt line | Inventory records accepted quantity, Accounts reconciles GRNI |
| Transport | StopConfirmed by stop revision | Sales limits billing to accepted quantity, Warehouse handles returns |
| Payroll | PayRunApproved by employer and run | Accounts posts once, Treasury prepares restricted batch |
| Treasury | ReceiptConfirmed by payment reference | Accounts allocates open items, Sales refreshes exposure |
| HR | EmploymentEnded by employment and date | Identity revokes grants, Assets checks custody |

Version APIs, validate schemas, paginate lists and limit request rates per tenant. Use a correlation ID throughout. Example POST /v1/orders/{id}/confirm accepts expected version and an idempotency key. Return order state and trace ID. Reject stale versions, insufficient permission and invalid transitions separately without revealing foreign records.

Include event ID, tenant, company, resource, version, timestamp, schema version and minimal payload. Authenticate producers. Recheck stored ownership. Deduplicate by consumer and event ID. Park missing predecessors. Retry transient failures with backoff, investigate uncertain payment outcomes and log authorized replays.

## Production checklist

- Separate development, test and production secrets. Use managed encryption, TLS, secret rotation, dependency checks, masked logs and synthetic test data. Verify restore access independently.
- Deliver backward-compatible schema expansions before switching readers. Backfill in resumable tenant batches. Compare counts and totals, then retire old columns after the rollback window.
- Monitor availability, latency, queue delay, failed postings, isolation denials, backup freshness and per-tenant load. Assign incident owners and trace alerts to runbooks.
- Proposed pilot targets pending load and cost validation — 99.9% monthly availability, p95 interactive reads below 2 seconds at 50 concurrent users per pilot tenant, recovery point within 15 minutes and service recovery within 4 hours. Include peak payroll and large reports in load tests.
- Encrypt backups and practise full recovery. For single-tenant recovery restore to an isolated environment, extract only authorized rows and files, validate referential integrity and totals, then reconcile later transactions before controlled import. Prove other tenants unchanged.
- On suspected disclosure limit affected access, preserve evidence, identify impacted records, notify the incident and privacy leads, assess reporting duties, remediate and independently verify before reopening.
- On offboarding freeze writes, export permitted data and attachments with counts and checksums, obtain acknowledgement, revoke tokens, apply retention and holds, schedule deletion including backup expiry and record evidence.
