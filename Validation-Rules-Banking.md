# Banking Validation Rules

## Primary balance formula

Computed Closing =
Opening Balance + Sum(Credits) - Sum(Debits)

## Validation outcomes

### Balanced
Delta = 0.00

### Statement inconsistency
Parsed line items are internally consistent, but the statement footer or printed closing balance disagrees.

### Summary mismatch
Computed totals and printed summary totals disagree, and cause has not yet been classified.

### Missing balance data
Required balance fields were not extracted.

## Review rule

The parser should never silently force a match to the bank's printed totals when line-item evidence disagrees.
