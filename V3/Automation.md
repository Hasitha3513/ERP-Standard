# Automation and AI review

[V3 guide](README.md) · [Technology evaluation](../V2/Technology.md) · [Acceptance plan](Assurance.md)

## Prefer explicit rules for decisions that must be reproducible

| Business question | Deterministic baseline | Optional assistant | Release boundary |
|---|---|---|---|
| How many compliant apparel cartons fit? | Minimum whole cartons possible across required sizes | Explain the limiting size and show missing units | Buyer ratio and inspected stock control packing |
| Has this supplier bill been received twice? | Match tenant, supplier, normalized invoice reference and source revision | Rank near-duplicates with different spellings | AP reviewer resolves uncertain candidates |
| Which claim evidence is missing? | Compare approved checklist with verified document types | Summarize missing items with authorized source links | Responsible reviewer decides eligibility |
| Which tickets may miss response targets? | Calculate remaining staffed minutes after approved pauses | Rank the queue using observed handling times | Never reset contractual clocks automatically |
| Which products may run short? | Net free inventory, confirmed receipts and independent demand | Forecast future demand by site and horizon | Planner approves changes before purchase or production |
| Which outlet totals need review? | Match expected and counted cash by shift | Highlight unusual patterns with reason and confidence | No automatic finding of wrongdoing or deduction from staff |

## Evaluation procedure

1. Choose an outcome that an independent person can verify. Keep a reviewed example set in Sinhala, Tamil and English where applicable. Use synthetic, authorized or appropriately de-identified evidence.
2. Compare a simple baseline and the proposed assistant on identical cases. Preserve separate evaluation data. For forecasts, do not use information that became available after the cutoff.
3. Test near-duplicate names, decimal punctuation, partial scans, stale terms, unavailable evidence, cross-tenant references and contradictory documents. A suggestion must disclose uncertainty and identify its source.
4. Measure missed items, incorrect suggestions, reviewer corrections, decision time and the effect of abstaining. Evaluate each language and high-impact class separately. The process owner defines acceptable thresholds.
5. Log the approved policy or model revision, evidence references, resulting suggestion and reviewer outcome under restricted access. Keep raw sensitive documents out of general diagnostics.
6. Provide a manual path. Disable the optional assistant independently of deterministic invoicing, payroll, custody, reporting and recovery.

## Worked review

An extraction tool suggests 13,000 from an invoice. The approved order and receipt imply 18,000. Hold the difference of 5,000, show both sources to the authorized reviewer and require a decision on the original document. Store the corrected suggestion separately from the supplier's issued amount. Repeating the extraction cannot publish another bill or override an approved correction.
