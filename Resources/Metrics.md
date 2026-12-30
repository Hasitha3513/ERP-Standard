# Report definitions and common traps

[Reference library](README.md) · [Reporting example](../Reporting/Field-Guide.md)

These are candidate definitions. Agree the unit being counted, date basis, exclusions and source before treating a metric as comparable across companies. Display “no eligible observations” for an empty denominator.

| Metric | Proposed calculation | Check before comparing |
|---|---|---|
| Net sales | Posted sales excluding tax less linked sales credits on the same basis | Decide credit date versus original sale cohort |
| Gross margin percentage | (Net sales − matched cost of sales) ÷ net sales × 100 | Flag zero or negative net sales separately |
| Receivables ageing | Unsettled amount as of cutoff grouped by days past due | Ignore receipts after cutoff when reproducing history |
| Available stock | Eligible on-hand less active unconsumed reservations | Exclude blocked units once, even if several hold reasons apply |
| Unit fill rate | Units supplied by promised date ÷ eligible units ordered × 100 | Normalize units and agree handling of cancellations |
| On-time in-full | Eligible orders meeting both time and full-quantity conditions ÷ eligible orders × 100 | A partially delivered order may contribute to fill rate but fail here |
| Vehicle cost per km | Sum of included trip costs ÷ sum of valid distance | Use total distance weighting, flag missing meters |
| Headcount | Distinct active employees as of selected date | A transfer should not count the same employee twice |
| Absence rate | Eligible absence minutes ÷ scheduled working minutes × 100 | Define eligible leave categories and holidays |
| First-pass yield | Units accepted without rework ÷ units entering inspection × 100 | Count each unit once at its first inspection |
| Project forecast variance | Approved cost budget − actual cost − estimated remaining cost | Avoid including open orders twice in remaining cost |
| First response time | Eligible business minutes from ticket opening to first qualifying reply | Define staffed hours and whether automatic acknowledgements count |

## Worked comparison

Order A needs 100 units and receives 90 on time. Order B needs 10 and receives all 10 on time. Both orders remain eligible.

- Unit fill rate is 100 ÷ 110 = 90.91%.
- On-time in-full is 1 ÷ 2 = 50%.
- Averaging the order percentages gives 95%. This answers a different question by giving each order equal weight.

For every published figure retain definition revision, refresh time, scope, currency, filters, source totals, exceptions and the route back to individual records.
