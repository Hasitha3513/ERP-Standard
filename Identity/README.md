# M02 · Access management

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
