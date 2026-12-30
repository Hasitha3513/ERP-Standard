# Requirements workshop

[Reference library](README.md) · [Reusable notes](Templates.md)

## Before the session

Invite the person doing the work, their reviewer, the next team receiving the result and someone who resolves exceptions. Ask for redacted examples of a normal document, one rejected document, a correction and the report used to check them. Replace names and identifiers with synthetic values.

## A 60-minute walkthrough

| Minutes | Activity | What to record |
|---|---|---|
| 0–10 | Ask the operator to narrate the last completed transaction | Trigger, customer promise, responsible team, evidence |
| 10–20 | Trace one line from its source to the final report | Document links, units, dates, amount basis, owner |
| 20–30 | Repeat with a shortage, rejection or partial payment | Allowed decisions, deadlines, escalation, residual balance |
| 30–40 | Ask who may initiate, approve, correct and view | Scope by tenant, company, branch, assignment and sensitive field |
| 40–50 | Recompute the result independently | Inputs, arithmetic, expected totals and report date |
| 50–60 | Read back the decisions and remaining disagreements | Decision owner, evidence needed, due date and affected module IDs |

## Questions that reveal hidden requirements

1. Which step still happens by phone, WhatsApp, paper or spreadsheet? What evidence remains when that person is absent?
2. If the same request arrives twice, how does the operator tell a retry from a second genuine order?
3. Which date changes stock, which changes the ledger and which starts a customer deadline?
4. Can a manager act for another branch? Who can inspect records after the temporary assignment ends?
5. What happens when the original period is closed, the approver has left or the device is offline?
6. Which report do two teams disagree on today? Ask both to explain the same three rows.
7. Which exception is rare but expensive? Ask for the last actual example, how it was resolved and what should stop recurrence.

## When two companies disagree

Record each company's rule and evidence independently. Look for a stable shared control and a variable business choice. For example, both companies preserve the accepted quantity. One holds the entire disputed invoice, while another permits approved partial payment. Document the default, allowed override, approver and effect on open balances. Avoid treating one pilot's behavior as universal.

End with a normal scenario, a failure scenario and a recovery scenario whose results the operator and reviewer can both calculate.
