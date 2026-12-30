# Sri Lanka invoice decision flow

Use the [local rule register](../Sri-Lanka/README.md) before activating any series.

1. Resolve seller company, registration history, document purpose, customer type, supply date, tax point, place and product classification. Select an approved ordinary invoice, receipt, tax invoice or adjustment template. Block tax invoice issuance where seller status is unresolved or ineligible.
2. Classify each line independently. Keep standard-rated, zero-rated, exempt and outside-scope results separate where applicable. A zero amount alone cannot determine classification. Store exemption evidence where needed.
3. Apply discounts, charges, inclusive or exclusive pricing, currency conversion and rounding in the order defined by the reviewed rule. Persist taxable bases and tax lines. Determine input tax eligibility separately. Evaluate turnover levies separately from customer-facing VAT.
4. Map every mandatory field from the applicable specification to source, format, validation and sample output. Include seller and buyer identifiers, issue date, serial, supply details, quantities, values, tax summary, total and original reference where required. Validate prescribed layout and any machine-readable data against the current specification.
5. Finalize series number, immutable rendering, journal and return-period link together. Mark reprints appropriately. Credit notes reference original lines, remaining adjustable balances and reason.
6. Match sales and purchase schedules to control accounts. Separate timing differences, reversals, disallowed credits and corrections. Prevent re-export from duplicating a filing.

Test mixed classifications, date changes, a missing identifier, two simultaneous invoice requests, partial credits and a reprint after a company address change.
