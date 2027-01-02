<!-- LK ERP submodule design -->
# M05.03 · Signatures

[Documents overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Document owner** — Freeze checksum and maintain the supporting records in `signer`.
- **Review** — Signing officer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Signature progress and expiry. Filter by permitted organization, status and date. Drill through to `signature_request` and its source evidence.

## Workflow

1. Freeze checksum.
2. Invite signers.
3. Verify confirmations.
4. Seal signed copy.

**Business rule** — A changed file invalidates pending signatures. Never mark complete with a missing mandatory signer.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M05.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Document owner"]) --> S0["Freeze checksum"]
    S0 --> S1["Invite signers"]
    S1 --> S2["Verify confirmations"]
    S2 --> S3["Seal signed copy"]
    S3 --> R(["Review outcome M05.03-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `documents.signature_request`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Document owner, Signing officer | Only assigned records and permitted fields |
| `.create`, `.update` | Document owner | New or returned drafts only. System events remain append-only |
| `.submit` | Document owner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Signing officer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Documents service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Signing officer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Signing officer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `signer.signer_ref`, `signer.proof_ref`.

## Database tables and fields


### `signature_request`

Primary key `(tenant_id, id)`. Unique `(tenant_id, request_no)`.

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
| `request_no` | text | Required | Request no |
| `file_revision_id` | uuid | Required | FK → [file_revision](../Documents/Attachments-and-versions.md) |
| `expires_at` | timestamptz | Required | Expires at |

### `signer`

Primary key `(tenant_id, id)`. Unique `(tenant_id, signature_request_id, line_no)`.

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
| `signature_request_id` | uuid | Required | FK → `signature_request` |
| `line_no` | integer | Required | Stable sequence within parent |
| `sequence_no` | integer | Required | Sequence no |
| `signer_ref` | text | Required | Signer ref · Restricted |
| `signed_at` | timestamptz | Optional | Signed at |
| `proof_ref` | text | Optional | Proof ref · Restricted |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md)
- **Used by** — No additional direct record links.
- **M05.03-A** — Run the workflow through “Seal signed copy”. Confirm the outcome in the signature progress and expiry report and inspect the actor, timestamp and source revision.
- **M05.03-B** — A changed file invalidates pending signatures. Never mark complete with a missing mandatory signer. Verify the affected records and audit trail after this case.
- **M05.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `documents.signature_request.approve`. Expect no disclosed record, no business update and a logged denial.
