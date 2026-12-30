# Copyable planning templates

[Reference library](README.md) · [Requirements workshop](Workshop.md)

Copy only the sections needed into a future Markdown planning note. Replace bracketed text. Keep illustrative values separate from confirmed decisions.

## 1. Business requirement

- Reference and linked submodule — [Mxx.yy / requirement ID]
- Actor and allowed scope — [role, company, branch, assigned records]
- Business outcome — [what the person must accomplish and why]
- Trigger and prerequisites — [source document, status, available quantity]
- Normal steps — [actor, action, evidence, next owner]
- Exceptions — [partial, duplicate, late, denied, cancelled, reversed]
- Effects — [stock, balance, reporting, notification or explicitly none]
- Evidence of completion — [independent report or observation]
- Status — [proposed / confirmed / disputed / superseded]
- Owner, reviewer and date — [names or roles]

## 2. Decision record

| Question | Response |
|---|---|
| Decision ID, scope and effective period | [ ] |
| Alternatives and trade-offs | [ ] |
| Chosen policy and reason | [ ] |
| Source evidence and reviewer | [ ] |
| Default, permitted exception and approval | [ ] |
| Existing documents affected | [ ] |
| Related reports and test cases | [ ] |
| Review trigger or replacement decision | [ ] |

**Example, proposed only.** D-01 applies to the pilot warehouse. If quantity billed exceeds accepted quantity, hold the entire invoice. The alternative is releasing matched lines separately. The owner must confirm which approach the supplier agreement and finance process permit. Link the decision to M21.08 and U04.

## 3. Screen or document review

| Element | Required details |
|---|---|
| Purpose | [decision or task] |
| Header and scope | [company, branch, date, reference, status] |
| Detail rows | [unit, amount, source and remaining quantity] |
| Fields and visibility | [editable, derived, masked, hidden] |
| Actions | [permission, valid state, confirmation, consequence] |
| Errors and recovery | [plain-language explanation and next safe action] |
| Print and accessibility | [language, paper, keyboard, mobile, fallback] |

## 4. Metric definition

- Name, owner, purpose and revision — [ ]
- One row represents — [order, line, employee, day or another unit]
- Numerator, denominator and empty result — [ ]
- Cutoff, timezone, currency and rounding — [ ]
- Included statuses, exclusions and correction treatment — [ ]
- Independent comparison and sample result — [ ]
- Authorized audience and export restrictions — [ ]

## 5. Acceptance result

| Requirement | Tester and scope | Starting evidence | Steps | Expected | Observed | Status | Follow-up |
|---|---|---|---|---|---|---|---|
| [ID] | [role] | [sample records] | [actions] | [exact totals] | [evidence] | [untested / passed / failed / blocked] | [owner and retest] |

## 6. Policy and source review

Record jurisdiction, authority, source URL, document reference, publication date, effective period, company applicability, exception criteria, reviewer, review date, sample calculation, boundary cases and superseded rule. Mark unknown applicability as unresolved. Keep historical evidence with the document version it informed.
