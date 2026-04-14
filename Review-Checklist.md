# Review Checklist

Use this checklist for every production run.

## Run Metadata

- Parser:
- Version:
- Git commit:
- Operator:
- Reviewer:
- Run date:
- Source ZIP(s):
- Output workbook:
- Output CSV:
- Output log:

## Input Completeness

- [ ] All expected ZIP files were present
- [ ] All expected PDFs were extracted
- [ ] Source files were preserved unchanged

## Parser Execution

- [ ] No fatal parser errors occurred
- [ ] Logs were generated successfully
- [ ] Workbook generated successfully
- [ ] CSV generated successfully if applicable

## Reconciliation Review

### Banking
- [ ] Opening balances reviewed
- [ ] Closing balances reviewed
- [ ] Monthly totals reviewed
- [ ] Statement inconsistencies documented
- [ ] Unresolved summary mismatches investigated

### AMEX
- [ ] Statement summaries parsed
- [ ] Gold summaries reviewed
- [ ] Plum summaries reviewed
- [ ] Charges / credits / payments totals reviewed
- [ ] Any missing summary fields documented

## Exception Review

- [ ] All `STATEMENT_INCONSISTENCY` rows reviewed
- [ ] All `MISSING_BALANCE_DATA` rows reviewed
- [ ] All `SUMMARY_MISMATCH` rows reviewed
- [ ] All `PARSER_WARNING` rows reviewed
- [ ] All `UNRESOLVED_CATEGORY` rows reviewed

## Overrides

- [ ] Category overrides reviewed
- [ ] Override rationale documented
- [ ] No parsed source values were overwritten silently
- [ ] Parsed vs used values remain distinguishable

## Final Acceptance

- [ ] Output is accepted for accounting use
- [ ] Output is accepted for reviewer handoff
- [ ] Output is accepted for release tagging

Prepared by:
Reviewed by:
Approved on:
