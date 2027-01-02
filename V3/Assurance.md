# Review, acceptance and operations

[V3 guide](README.md) · [UI review](../Resources/Screens.md) · [Language and print tests](../Resources/Localization.md) · [Release plan](../Delivery/README.md)

## From one profile to a pilot

Select the industry ID, principal workflow, involved shared modules, applicable company policies and external systems. Recompute the two examples independently. Exercise all eleven profile tests with synthetic evidence. Record results separately for the happy path, partial completion, exception, reversal and replay.

| Test record | Evidence to retain |
|---|---|
| Requirement and revision | Industry, submodule, linked core ID, approved rule version |
| Starting state | Tenant, company, site, operator and independent reviewer, source references, cutoff |
| Action | Input, decision, changed fields, competing action or failure introduced |
| Expected | Exact quantity, amount, custody, remaining authority and allowed visibility |
| Observed | Independent report or evidence link, result time, unresolved difference |
| Verdict | Untested, passed, failed or blocked, with owner, correction and retest reference |

## UI and document checks

- Show the active organization and business date on lists and confirmation screens. Keep identifiers readable on mobile and accessible without relying on color.
- For a disputed line, display the expected result, observed value, prior applications, permitted correction and responsible reviewer. Do not expose the contents of another tenant during a denied request.
- Separate a draft, a verified decision, a pending downstream acknowledgement and a confirmed result. Display a safe next action for each state.
- Test a receipt on a narrow printer, an A4 multi-page statement, mixed-language names, a long reference, zero and blank values, negative adjustments, keyboard navigation, offline work and interrupted upload.

## Load and isolation rehearsal

| Scenario | Measure | Evidence of success |
|---|---|---|
| Two outlets sell the last unit | Accepted claims, remaining balance, wait time | No oversell under strict online policy. Offline conflicts follow the agreed exception route |
| One large tenant runs payroll during another tenant's checkout peak | Per-tenant latency and queue age | Agreed service targets hold independently and no records cross boundaries |
| Delayed event arrives after a newer amendment | Outcome revision and stale-event count | No regression to earlier issued terms |
| Report refresh fails halfway | Last complete cutoff and displayed totals | Prior complete snapshot remains accessible with a visible freshness warning |
| External interface changes unit or date format | Rejected rows and matched source totals | Incompatible rows are isolated and supported rows are not duplicated |

Agree representative volumes and numeric targets for each pilot using the [operations plan](../Design/Operations.md). Measure both response time and time to final business confirmation.

## Recovery exercise

1. Select a cutoff and independently record active documents, cash totals, stock by owner and site, open liabilities and outstanding external operations.
2. Restore into an isolated review environment. Verify that the selected tenant's export contains no sibling organization, attachment, audit record or dashboard total outside scope.
3. Reconcile activity after cutoff, including operations accepted externally while local confirmation was missing. Never replay a settled payment to make an internal report agree.
4. Recheck balances, pending approvals, delegated access expiry and current rule versions. Record elapsed recovery time and missing data separately.
5. The service owner and business reviewer decide whether to resume. Assign unresolved differences and rehearse remediation before acceptance.

The library supplies design examples and proposed tests. Markdown validation confirms document structure only. No operational acceptance, performance target or legal compliance has been demonstrated.
