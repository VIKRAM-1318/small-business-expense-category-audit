# Small Business Expense Category Audit — Showcase

**$12 one-time on Agensi** · by Vikram R · [Agensi creator profile](https://www.agensi.io/creators/agensi-io-creators-vikram-r) · [GitHub](https://github.com/VIKRAM-1318)

Drop in a month of business expenses and get every miscategorized charge flagged with the right IRS Schedule C category and the dollars at stake.

> **NOT TAX ADVICE:** this skill is not tax advice. A CPA should review categorization before any filing.

## What you get when you buy it

- `SKILL.md` — gated multi-stage workflow (collect → audit → validate → present → hand over) with `[ASSUMPTION]` discipline
- `scripts/main_pipeline.py` — the audit: deterministic vendor-pattern + keyword rules against Schedule C categories, Markdown + JSON output (Python 3, stdlib only)
- `scripts/validate_output.py` — the validator: re-computes totals, checks counts and the dollars-reclassified reconciliation, must report 0 errors
- `references/decision_matrix.md` — category rules and edge cases (meals vs entertainment, personal vs business, split expenses)
- `references/failure_modes.md` — common traps and recovery (ambiguous vendors, duplicates, refunds logged as expenses)
- `templates/output_template.md` — the audit report scaffold
- `sample_data/` — fictional 24-row sample + its verified dry-run output
- `README.md`, `CHANGELOG.md`, `LICENSE` (Commercial-Restricted Notice)

## Verified sample output

Real dry run on the included fictional sample (24 rows, $4,192.51 total expenses), 2026-12-09:

```text
Rows checked: 24
Total expenses: $4,192.51
Miscategorized: 6
Personal flags: 1
Duplicate charges: 1
Refunds: 1
Review rows: 0
Total flags: 9
Dollars reclassified: $979.29
```

- Delta Air Lines $289.10 — claimed Meals → **Travel**
- Google Ads $275.00 — claimed Office Expenses → **Advertising**
- Chipotle $47.80 — claimed Travel → **Meals**
- Acme Office Supply $62.40 — claimed Advertising → **Office Expenses**
- AT&T $94.99 — claimed Travel → **Utilities**
- Marriott $210.00 — claimed Meals → **Travel**
- Netflix $15.49 — claimed Office Expenses → **Personal — not deductible**
- Google Ads $450.00 — **DUPLICATE** (same charge twice)
- Amazon −$59.99 — **REFUND** (a credit, not an expense)

Validator result: `Validation passed: 0 errors`.

## How it works

1. Feed it an expenses CSV (`date`, `vendor`, `description`, `amount`, `claimed_category`).
2. Vendor patterns decide first (airlines and hotels → Travel, ad platforms → Advertising), with a keyword fallback on the description. Unknown vendors go to REVIEW — never auto-assigned.
3. Personal vendors are flagged PERSONAL and never re-categorized as business expenses. Duplicates and refunds are flagged separately.
4. You get the flagged-rows table with the suggested category per row and the dollars reclassified.

## Buy it

**$12 one-time on Agensi:** https://agensi.io/skills/small-business-expense-category-audit

## Limits

Not tax advice, not bookkeeping, not a filing. Meals are generally only 50% deductible and entertainment is generally not deductible — the audit names the category, it does not compute the deductible amount. Sample data is fictional. No customer results are claimed.
