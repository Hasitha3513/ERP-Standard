<!-- LK ERP submodule design -->
# M09.01 · Registrations and tax rules

[Tax overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Tax analyst** — Confirm company applicability and maintain the supporting records in `tax_rule`.
- **Review** — Tax reviewer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Registration expiries and rule gaps. Filter by permitted organization, status and date. Drill through to `tax_registration` and its source evidence.

## Workflow

1. Confirm company applicability.
2. Capture dated instrument.
3. Test boundaries.
4. Release rules.

**Business rule** — Missing applicable rules hold issue. Preserve a distinct approved non-applicable result.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M09.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Tax analyst"]) --> S0["Confirm company applicability"]
    S0 --> S1["Capture dated instrument"]
    S1 --> S2["Test boundaries"]
    S2 --> S3["Release rules"]
    S3 --> R(["Review outcome M09.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `tax.tax_registration`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Tax analyst, Tax reviewer | Only assigned records and permitted fields |
| `.create`, `.update` | Tax analyst | New or returned drafts only. System events remain append-only |
| `.submit` | Tax analyst | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Tax reviewer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Tax service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Tax reviewer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Tax reviewer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `tax_registration.reference`.

## Database tables and fields


### `tax_registration`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, registration_code)`.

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
| `registration_code` | text | Required | Registration code |
| `tax_type` | text | Required | Tax type |
| `reference` | text | Required | Reference · Restricted |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |

### `tax_rule`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, tax_registration_id, line_no)`.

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
| `tax_registration_id` | uuid | Required | FK → `tax_registration` |
| `line_no` | integer | Required | Stable sequence within parent |
| `classification` | text | Required | Classification |
| `source_url` | text | Required | Source url |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |
| `rate` | decimal(20,10) | Optional | Rate |
| `basis_formula` | text | Required | Basis formula |
| `revision` | integer | Required | Revision |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — [Tax · SSCL assessment](../Tax/SSCL-assessment.md), [POS · Scanning and checkout](../POS/Scanning-and-checkout.md), [Sales · Customer invoicing](../Sales/Customer-invoicing.md), [Tax · Returns and payments](../Tax/Returns-and-payments.md), [Tax · VAT and invoice validation](../Tax/VAT-and-invoice-validation.md), [Tax · Withholding and certificates](../Tax/Withholding-and-certificates.md)
- **M09.01-A** — Run the workflow through “Release rules”. Confirm the outcome in the registration expiries and rule gaps report and inspect the actor, timestamp and source revision.
- **M09.01-B** — Missing applicable rules hold issue. Preserve a distinct approved non-applicable result. Verify the affected records and audit trail after this case.
- **M09.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `tax.tax_registration.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Tax · Tax exceptions and amendments](../Tax/Tax-exceptions-and-amendments.md)
