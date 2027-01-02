<!-- LK ERP submodule design -->
# M15.02 · Clock imports

[Attendance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Timekeeper** — Validate device and maintain the supporting records in `punch`.
- **Review** — Attendance supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Missing mappings and import latency. Filter by permitted organization, status and date. Drill through to `clock_device` and its source evidence.

## Workflow

1. Validate device.
2. Map employee reference.
3. Normalize event time.
4. Deduplicate.
5. Queue unmatched events.

**Business rule** — Keep external event ID unique per device. Persist punch events without raw biometric samples.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M15.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Timekeeper"]) --> S0["Validate device"]
    S0 --> S1["Map employee reference"]
    S1 --> S2["Normalize event time"]
    S2 --> S3["Deduplicate"]
    S3 --> S4["Queue unmatched events"]
    S4 --> R(["Review outcome M15.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `attendance.clock_device`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Timekeeper, Attendance supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Timekeeper | New or returned drafts only. System events remain append-only |
| `.submit` | Timekeeper | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Attendance supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Attendance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Attendance supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Attendance supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `clock_device`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, device_code)`.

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
| `device_code` | text | Required | Device code |
| `site_ref` | text | Required | Site ref |
| `timezone` | text | Required | Timezone |
| `provider` | text | Required | Provider |
| `last_sync` | timestamptz | Optional | Last sync |

### `punch`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, clock_device_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, clock_device_id, source_event`.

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
| `clock_device_id` | uuid | Required | FK → `clock_device` |
| `line_no` | integer | Required | Stable sequence within parent |
| `source_event` | text | Required | Source event |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `punched_at` | timestamptz | Required | Punched at |
| `direction` | text | Required | Direction |
| `received_at` | timestamptz | Required | Received at |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md)
- **Used by** — No additional direct record links.
- **M15.02-A** — Run the workflow through “Queue unmatched events”. Confirm the outcome in the missing mappings and import latency report and inspect the actor, timestamp and source revision.
- **M15.02-B** — Keep external event ID unique per device. Persist punch events without raw biometric samples. Verify the affected records and audit trail after this case.
- **M15.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `attendance.clock_device.approve`. Expect no disclosed record, no business update and a logged denial.
