<!-- LK ERP submodule design -->
# M14.05 · Employee profiles

[HR overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **HR officer** — Check duplicate identity and maintain the supporting records in `emergency_contact`, `employee_bank`, `employee_identity`.
- **Review** — HR manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Restricted employee directory and missing documents. Filter by permitted organization, status and date. Drill through to `employee` and its source evidence.

## Workflow

1. Check duplicate identity.
2. Verify personal data.
3. Register emergency contacts.
4. Activate self-service.

**Business rule** — Employee number stays stable across rehire. Managers must not see identity tokens or private contacts by default.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M14.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["HR officer"]) --> S0["Check duplicate identity"]
    S0 --> S1["Verify personal data"]
    S1 --> S2["Register emergency contacts"]
    S2 --> S3["Activate self-service"]
    S3 --> R(["Review outcome M14.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `hr.employee`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | HR officer, HR manager | Only assigned records and permitted fields |
| `.create`, `.update` | HR officer | New or returned drafts only. System events remain append-only |
| `.submit` | HR officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | HR manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped HR service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | HR manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized HR manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `employee.legal_name`, `employee.birth_date`, `employee.nic_token`, `employee.passport_token`, `emergency_contact.name`, `emergency_contact.phone`, `employee_identity.identifier_token`.

Employees may read their own profile and propose changes. Identity and bank changes require HR verification. Managers receive work-directory fields only.

## Database tables and fields


### `employee`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, employee_no)`.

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
| `employee_no` | text | Required | Employee no |
| `legal_name` | text | Required | Legal name · Restricted |
| `preferred_name` | text | Required | Preferred name |
| `birth_date` | date | Required | Birth date · Restricted |
| `nic_token` | text | Optional | Nic token · Restricted |
| `passport_token` | text | Optional | Passport token · Restricted |
| `membership_id` | uuid | Optional | FK → [membership](../Identity/Memberships.md) |

### `emergency_contact`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, employee_id, line_no)`.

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
| `employee_id` | uuid | Required | FK → `employee` |
| `line_no` | integer | Required | Stable sequence within parent |
| `name` | text | Required | Name · Restricted |
| `relationship` | text | Required | Relationship |
| `phone` | text | Required | Phone · Restricted |
| `priority` | integer | Required | Priority |

### `employee_bank`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, employee_id, line_no)`. Match the employee to the verified owner of the selected beneficiary account.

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
| `employee_id` | uuid | Required | FK → `employee` |
| `line_no` | integer | Required | Stable sequence within parent |
| `bank_account_id` | uuid | Required | FK → [bank_account](../Treasury/Bank-accounts-and-beneficiaries.md) |
| `effective_from` | date | Required | Effective from |
| `verified_at` | timestamptz | Optional | Verified at |
| `allocation` | decimal(20,10) | Required | Allocation |

### `employee_identity`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, employee_id, line_no)`.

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
| `employee_id` | uuid | Required | FK → `employee` |
| `line_no` | integer | Required | Stable sequence within parent |
| `kind` | text | Required | Kind |
| `identifier_token` | text | Required | Identifier token · Restricted |
| `verified_at` | timestamptz | Optional | Verified at |
| `expires` | date | Optional | Expires |

## Dependencies and acceptance checks

- **References** — [Treasury · Bank accounts and beneficiaries](../Treasury/Bank-accounts-and-beneficiaries.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — [Treasury · Bank accounts and beneficiaries](../Treasury/Bank-accounts-and-beneficiaries.md), [HR · Contracts and appointments](../HR/Contracts-and-appointments.md)
- **M14.05-A** — Run the workflow through “Activate self-service”. Confirm the outcome in the restricted employee directory and missing documents report and inspect the actor, timestamp and source revision.
- **M14.05-B** — Employee number stays stable across rehire. Managers must not see identity tokens or private contacts by default. Verify the affected records and audit trail after this case.
- **M14.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `hr.employee.approve`. Expect no disclosed record, no business update and a logged denial.

## Handoff control

Employees submit proposed changes with evidence. Original verified details remain authoritative until an eligible reviewer confirms the request. A change to payment instructions requires separate verification.

See [M37.04 · Employee self-service](../Portals/Employee-self-service.md).
