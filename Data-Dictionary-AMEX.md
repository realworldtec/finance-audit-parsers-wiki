# AMEX Data Dictionary

## Annual Detail tab

### Date
Transaction posting date parsed from the statement.

### Card Type
Gold, Plum, or Other.

### Cardholder
Resolved cardholder name when available.

### Card Last 5
Resolved card identifier.

### Description
Normalized transaction description.

### Amount
Signed transaction value.
- positive = charge
- negative = payment or credit

### Type
Charge, Credit, or Payment.

### Category
Machine-assigned category.

### Category Override
Reviewer-entered override category.

### Category Used
Effective category used in reporting.

### Review Needed
Yes when category remains unresolved.

### Source Filename
Statement PDF filename.

## Payments Detail tab
Subset of Annual Detail containing only payments.

## Account Balances tab
Statement summary values extracted from page 1 of each statement.
