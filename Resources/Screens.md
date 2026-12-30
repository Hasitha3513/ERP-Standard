# Screen review guide

[Reference library](README.md) · [Language and print checks](Localization.md)

## Start from a task

For each screen, write the actor, decision, minimum evidence, permitted action and expected next owner. A reviewer should be able to explain why the action is available and what will change.

### Example · supplier bill review

**Header** — company, branch, supplier, bill reference, currency, document date, due date and status.

| Line | Ordered | Accepted | Previously billed | Billed now | Eligible before this bill | Decision |
|---|---:|---:|---:|---:|---:|---|
| A | 10 | 8 | 3 | 5 | 5 | Quantity matches |
| B | 6 | 4 | 0 | 6 | 4 | Two units disputed |

Show unit price, currency, tax basis and prior credits separately. Under a strict whole-bill hold, neither line is released for payment. Display the affected line, reason, responsible buyer and next review date. A valid line is still a valid match while the overall bill is held.

**Actions** — View receipt, request corrected bill, submit exception, return to preparer. Show the approval threshold and reason when approval is unavailable. Never give the bill preparer a shortcut to edit the receipt.

## States every design should cover

| Condition | What the person should see | Safe next step |
|---|---|---|
| Empty first use | No records and the required setup | Open permitted setup or contact owner |
| No search results | Active filters | Clear filters without losing the underlying list |
| Insufficient access | A generic unavailable message | Request access without disclosing another tenant's records |
| Another person edited | Changed fields and latest authorized revision | Reload and reapply only intended edits |
| Timed-out submission | Confirmation unknown and the original reference | Check status before trying again |
| Offline | Last successful sync and pending local actions | Reconnect and reconcile conflicts |
| Partly processed batch | Accepted, rejected and uncertain counts | Review rejected rows without resending successful rows |
| Locked month | Locked period and permitted correction route | Request review or propose an authorized adjustment |
| Restricted information | Masked values and purpose of disclosure | Request a time-limited authorized view |

Review tab order, keyboard-only entry, scan focus, phone layout, large text, visible labels, status text independent of color, readable totals and recovery of unsaved drafts. Test the actual work surface, including narrow receipt printers and low-connectivity delivery routes.
