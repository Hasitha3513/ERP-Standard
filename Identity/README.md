# M02 · Access management

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Security admin / access reviewer

**Practical example** — [Access changes](Field-Guide.md)

## Functional scope

Sign-in, MFA, SSO, membership, role assignments, devices and service accounts.

## Main workflow

Invite → verify → assign approved scope → review → revoke.

## Data and interfaces

- Key business fields include principal, tenant, company and branch scope, role, expiry.
- Coordinate with [Platform](../Platform/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Access review, privileged sessions, conflicting duties.

## Acceptance scenario M02-01

A user removed during an export cannot download the finished file.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M02.01 | [Federation and sign-in](Federation-and-sign-in.md) | `identity_provider`, `login_attempt` | Security administrator → Security lead |
| M02.02 | [Memberships](Memberships.md) | `membership`, `membership_scope` | Tenant administrator → Access reviewer |
| M02.03 | [Roles and grants](Roles-and-grants.md) | `access_role`, `role_permission`, `role_conflict` | Security administrator → Access reviewer |
| M02.04 | [Role assignments](Role-assignments.md) | `role_assignment`, `access_review` | Security administrator → Access reviewer |
| M02.05 | [Devices and sessions](Devices-and-sessions.md) | `user_session`, `session_event` | Session administrator → Security lead |
| M02.06 | [Service accounts](Service-accounts.md) | `service_account`, `service_key`, `service_grant` | Integration administrator → Security lead |
| M02.07 | [Access recertification](Access-recertification.md) | `access_campaign`, `grant_review` | Access analyst → Independent access reviewer |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Identity))
    M02.01 Federation and sign-in
    M02.02 Memberships
    M02.03 Roles and grants
    M02.04 Role assignments
    M02.05 Devices and sessions
    M02.06 Service accounts
    M02.07 Access recertification
```

### Related end-to-end journeys

- [55 · Hire to retire](../V2/55-Hire-to-retire.md)
- [99 · Administer to operate](../V2/99-Administer-to-operate.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M02.01 · Federation and sign-in](Federation-and-sign-in.md) | Security administrator → Security lead | Configure issuer | Resolve active membership |
| [UC-M02.02 · Memberships](Memberships.md) | Tenant administrator → Access reviewer | Invite verified address | Review or revoke |
| [UC-M02.03 · Roles and grants](Roles-and-grants.md) | Security administrator → Access reviewer | Define duties | Publish role |
| [UC-M02.04 · Role assignments](Role-assignments.md) | Security administrator → Access reviewer | Request role | Recertify or revoke |
| [UC-M02.05 · Devices and sessions](Devices-and-sessions.md) | Session administrator → Security lead | Verify device | Expire or revoke |
| [UC-M02.06 · Service accounts](Service-accounts.md) | Integration administrator → Security lead | Register workload | Disable |
| [UC-M02.07 · Access recertification](Access-recertification.md) | Access analyst → Independent access reviewer | Snapshot active grants | Revoke and verify |
