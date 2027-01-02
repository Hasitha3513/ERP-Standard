<!-- LK ERP submodule design -->
# M27.01 · Specifications and sampling

[Quality overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Quality engineer** — Identify product and maintain the supporting records in `quality_limit`.
- **Review** — Quality manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Effective specifications and missing limits. Filter by permitted organization, status and date. Drill through to `specification` and its source evidence.

## Workflow

1. Identify product.
2. Define sampling plan.
3. Configure limits.
4. Approve specification.

**Business rule** — Lower bound cannot exceed upper bound. Freeze revision on inspection creation.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M27.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Quality engineer"]) --> S0["Identify product"]
    S0 --> S1["Define sampling plan"]
    S1 --> S2["Configure limits"]
    S2 --> S3["Approve specification"]
    S3 --> R(["Review outcome M27.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `quality.specification`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Quality engineer, Quality manager | Only assigned records and permitted fields |
| `.create`, `.update` | Quality engineer | New or returned drafts only. System events remain append-only |
| `.submit` | Quality engineer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Quality manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Quality service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Quality manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Quality manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `specification`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, spec_no, revision)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable record identifier |
| `state` | text | Required | Lifecycle status |
| `version` | integer | Required | Optimistic lock, starts at 1 |
| `created_at` | timestamptz | Required | Creation time in UTC |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Last change in UTC |
| `updated_by` | uuid | Required | Last principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `spec_no` | text | Required | Spec no |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `revision` | integer | Required | Revision |
| `sampling_method` | text | Required | Sampling method |
| `sample_size` | integer | Required | Sample size |

### `quality_limit`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, specification_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, specification_id, characteristic`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable record identifier |
| `state` | text | Required | Lifecycle status |
| `version` | integer | Required | Optimistic lock, starts at 1 |
| `created_at` | timestamptz | Required | Creation time in UTC |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Last change in UTC |
| `updated_by` | uuid | Required | Last principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `specification_id` | uuid | Required | FK → `specification` |
| `line_no` | integer | Required | Stable sequence within parent |
| `characteristic` | text | Required | Characteristic |
| `unit_id` | uuid | Optional | FK → [unit](../Master-Data/Units-and-conversions.md) |
| `lower` | decimal(20,6) | Optional | Lower |
| `upper` | decimal(20,6) | Optional | Upper |
| `required` | boolean | Required | Required |

## Dependencies and acceptance checks

- **References** — [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Master-Data · Units and conversions](../Master-Data/Units-and-conversions.md)
- **Used by** — [Quality · Inspections](../Quality/Inspections.md)
- **M27.01-A** — Run the workflow through “Approve specification”. Confirm the outcome in the effective specifications and missing limits report and inspect the actor, timestamp and source revision.
- **M27.01-B** — Lower bound cannot exceed upper bound. Freeze revision on inspection creation. Verify the affected records and audit trail after this case.
- **M27.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `quality.specification.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Product-Lifecycle · Design revisions](../Product-Lifecycle/Design-revisions.md)
