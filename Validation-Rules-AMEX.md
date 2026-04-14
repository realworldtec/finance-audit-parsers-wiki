# AMEX Validation Rules

## Transaction sign convention

- Charge = positive
- Credit = negative
- Payment = negative

## Summary review expectations

For each statement, where available:
- previous balance
- payments/credits
- new charges
- fees
- interest charged
- new balance
- minimum payment due

## Validation outcomes

### Balanced
Statement summary fields are extracted and internally plausible.

### Missing balance data
One or more required summary fields could not be extracted.

### Parser warning
Unexpected section or header behavior occurred but the statement still parsed.

### Unresolved category
Transaction remains uncategorized after rules and overrides were considered.
