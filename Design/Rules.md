# Shared requirements for M01–M39

Apply these requirements to every feature ticket. A module README lists the business-specific additions.

## Ownership and isolation

A tenant is a subscribing organization. One tenant may own many legal companies. Each company has its own registrations, ledger, fiscal calendar, base currency, branches and sites. A warehouse belongs to one company and may serve several branches. Departments and projects are reporting dimensions. A person can have memberships in multiple tenants but works in one explicit context at a time.

1. Authenticate the principal. Resolve the selected tenant from active membership on the server. Check subscription, module, company, site, action, field visibility and record ownership on every request. Deny missing context. A supplied company ID grants no access.
2. Proposed starting point is a modular application with a shared relational database, tenant-scoped rows and database row policies. Use a restricted application role. Set tenant context within each transaction and clear it on connection reuse. Reject mismatched parent references using composite foreign keys. Separate databases remain an option for customers with contractual isolation needs.
3. Scope files, temporary links, search indexes, analytics, caches, job queues, logs, backups and integration identities too. Recheck permissions at download and job execution. Separate provider metadata and billing from business records.
4. Require MFA for privileged users. Support access requires a ticket, approved scope, expiry and a session log. Disable standing access to business data. Review grants after job changes and at defined intervals.

## Common user experience

- Provide a searchable list with saved filters, detail view with history, keyboard-friendly create/edit forms, an exception queue and print preview where applicable. Show the active company and branch beside document numbers.
- Validate required fields and date ranges before submission. Preserve entered values on failure. Show row-level import errors, a preview and totals before commit. Reject duplicate import batches. Sanitize spreadsheet exports.
- Support mobile layouts for field work, keyboard navigation, readable contrast, screen-reader labels, localized messages, low-bandwidth retries and visible sync status.
- Draft → submitted → approved → executed or posted. Return rejected items with reason. Version all edits and require reapproval for material changes. Posted entries use linked reversals. Record voided numbers. Never recycle a finalized number.
- Version tenant custom fields, numbering sequences, approval thresholds, terms and print templates. Use typed validation and approved extension points. Preserve old values on historical records.

## Record contract

| Layer | Required information |
|---|---|
| Owned record | tenant_id, id, applicable company_id and branch_id, state, version, created/updated actor and UTC time |
| Document | type, series, number, business date, source references, currency, rate and effective policy versions |
| Line | immutable line ID, item or account, unit, base quantity, net, tax breakdown, dimensions and source line |
| Audit event | actor or service, context, action, masked change, reason, time and correlation ID |
| Approval | target revision, policy version, step, assigned role, decision, time, comment and delegation |

Use decimal arithmetic. Define quantity precision per unit and currency rounding per policy. Persist calculation inputs and assign residuals deterministically. Prevent stale updates through version checks. Distinguish transaction date, accounting date and event time.

## Permissions to test

| Role | Allowed | Denied by default |
|---|---|---|
| Tenant administrator | Invite and configure | Payroll details and payment release |
| Branch manager | Approve within assigned limit | Own requests, other branches |
| Buyer | Create orders | Confirm own receipt or pay supplier |
| Receiver | Record physical quantities | Change price or supplier bank |
| Accountant | Prepare journals and batches | Approve own journal or release own batch |
| Payroll officer | Prepare scoped runs | Authorize own run |
| Employee or driver | Own payslips or assigned stops | Colleague pay or unassigned trips |
| Auditor | Approved read-only evidence | Edits and unrestricted exports |

Review combined roles for conflicts. Small teams must record an independent review arrangement before exceptions go live.

See [OWASP multi-tenant guidance](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html) for the isolation review.
