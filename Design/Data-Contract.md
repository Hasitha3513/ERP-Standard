# Shared database and workflow conventions

[ERP index](../README.md) · [550 tables](Tables.md) · [Permissions](Permissions.md) · [Sri Lanka setup](../Sri-Lanka/README.md)

These are proposed logical schemas. PostgreSQL-style types make precision and relationships explicit. Physical migrations, database policies and application code remain implementation work.

## Reading a specification

For example, [M14.05 Employee profiles](../HR/Employee-profiles.md) owns an employee and child contacts, payment instructions and identity references. [M14.06 Contracts](../HR/Contracts-and-appointments.md) may create multiple employment periods for that person. Attendance and payroll use the relevant employment period. A returning worker can therefore keep a stable employee number while receiving new employment terms.

The first table in each file is the root. Each subsequent table belongs to that root. The stable line number distinguishes multiple entries. If a line references a sibling, verify that both belong to the same root where the relationship is local. An explicit reference to an earlier document or another batch must instead preserve its original root.

## Partitions and keys

- Register a tenant once with globally unique id and slug. For this root alone set tenant_id equal to id. All other tenant_id fields reference that registered ID. Provider metadata uses a separate access boundary even when it shares the same identifier.
- For a company-owned target join on tenant_id, company_id and the target ID. For a tenant-wide target join on tenant_id and target ID. For company_id itself join (tenant_id, company_id) to company(tenant_id, id). Where branch is present, verify branch membership in that company as well.
- A tenant-wide master does not automatically grant access to each consuming company. Tenant-wide documents, audit events, approval cases and background jobs inherit the linked record’s scope. Deny access when the source cannot be resolved. Group reporting requires explicit rights for every included company.
- Use compound foreign keys or equivalent enforced ownership checks. Never trust tenant or branch selectors received in a form. Check that the parent and all supplied child IDs are in scope before writing any row. Index foreign keys using the same leading scope columns.
- Fields named source_ref or similar may denote one of several source types. Store a stable typed reference containing the resource type and scoped ID, or a namespaced external reference. Verify the resource type against an allowlist. A reference string never grants permission.
- Use separate scoped uniqueness for natural document numbers, external messages, imports and provider callbacks. Normalize whitespace and case according to the identifier policy. For nullable keys define uniqueness of missing values explicitly. Require minimum line_no and version of 1.
- Restrict parent deletion while referenced. Void unused finalized numbers with a reason. Recurring records need distinct occurrence keys. A reversal is a new record referencing the original.

## Field interpretation

| Type or label | Interpretation |
|---|---|
| Required | Non-null on persisted business records. An incomplete draft may live in staging until validated |
| Optional | Nullable, subject to workflow requirements. A missing amount differs from zero |
| Restricted | Separate field grant, masking on ordinary reads, audited disclosure and redacted exports. Inherit any stricter parent classification |
| uuid | System-generated identity or scoped reference. created_by and updated_by identify an authenticated human or service principal |
| text | Validate format, length, language and allowed values per use. Preserve leading zeros on business identifiers |
| date, time, timestamptz | Business date, local wall-clock time and absolute instant respectively. Resolve local boundaries using Asia/Colombo |
| decimal(20,4) | Money before final presentation rounding. Use explicit document currency or the company book currency |
| decimal(20,6) | Quantities and measured units. Enforce product precision after conversion |
| decimal(20,10) | Factors and ratios. Store 25% as 0.25. Multipliers and exchange rates use their actual factors |
| jsonb | Validate against a versioned schema. Keep controlling financial values and permissions in typed columns |
| boolean, integer | Explicit yes/no and integral values. Validate non-negative counters and ranges |

Store protected tokens instead of raw secrets. Files use private object references. Classify free-text notes, identities, uploaded documents, financial and payroll records by context even when a single field lacks the Restricted marker.

## Workflow transitions

The numbered business workflow in each file defines the actual operations. Use only the matching lifecycle below. The common permission suffixes are an upper bound. Disable unsupported actions even if the user holds that role.

| Record class | Allowed path | Failure handling |
|---|---|---|
| Master or rule | Draft → reviewed → active → retired | Reject overlapping effective windows, keep historical revisions |
| Financial or stock transaction | Draft → submitted → authorized → posted → reversed if necessary | Return with reason before posting, compensate after posting |
| Case or task | Open → assigned → in progress → resolved → verified | Hold with an owner and due date or reopen with evidence |
| Machine event | Received → validated → applied → acknowledged | Reject invalid content, retry transient failures, isolate repeated errors |
| Session or temporary grant | Requested → verified → active → expired or revoked | Deny further actions immediately on expiry or revocation |
| Report or export | Requested → authorized → generated → delivered → expired | Recheck scope at retrieval, suppress unapproved delivery |
| Evidence or audit | Appended → retained → disposed under approved rules | No ordinary edit, return, reverse or delete action |

For any transition check permission, scope, current state, expected version and effective policy. Commit the business changes, audit record and pending output events in the same transaction. Publish to other systems after commit. Recheck idempotency at every consumer. Do not enqueue an external side effect after a failed write.

## Implementation checks

1. Define length limits, enum values, numeric bounds, dated policy versions and SQL constraints before generating migrations. Map reserved names to safe physical identifiers.
2. For high-volume tables test scoped indexes on status and business date, natural keys, source references, pending tasks and event retry times.
3. Rehearse two tenants with identical document numbers, two companies in one tenant, two branches and one employee who changes companies. Include conflicting role grants and a revoked session.
4. Run module tests and [end-to-end scenarios](Transactions.md). Compare source quantities, journals and role-scoped output. A document review alone does not demonstrate runtime isolation.
