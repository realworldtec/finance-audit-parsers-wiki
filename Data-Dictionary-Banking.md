# Banking Data Dictionary

## Transactions tab

### Date
Transaction date from the statement detail section.

### Detail
Normalized transaction description as parsed from the source PDF.

### Debits
Positive debit amount. Blank when the row is a credit.

### Credits
Positive credit amount. Blank when the row is a debit.

### Running Balance
Derived running balance based on opening balance and parsed transaction sequence.

### Notes
Parser or reviewer notes, such as check gap warnings.

### Category
Assigned category, if categorization is enabled.

## Summary tab
Monthly rollup of parsed activity.

## Balances tab
Opening balance, computed closing, stated closing, delta, validation, source PDF.
