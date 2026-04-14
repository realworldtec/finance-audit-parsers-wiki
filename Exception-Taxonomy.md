# Exception Taxonomy

This document defines the standard exception classes used across both parsers.

## Core Status Classes

### BALANCED
The parsed result reconciles exactly to the source statement math.

### STATEMENT_INCONSISTENCY
The source statement is internally inconsistent.

Use when:
- parsed line items sum correctly
- parser output is internally consistent
- bank/card statement printed total does not match printed line items

### MISSING_BALANCE_DATA
The parser found the statement but could not extract one or more required balance fields.

### SUMMARY_MISMATCH
A statement summary total does not match the parsed transaction totals, and the issue has not yet been classified as a source-document inconsistency.

### PARSER_WARNING
A non-fatal parser anomaly was detected.

### UNRESOLVED_CATEGORY
A transaction could not be confidently assigned to a category.

### MANUAL_OVERRIDE_APPLIED
A human reviewer changed a parsed or suggested value after review.

## Workbook label guidance

- `✓ Balanced`
- `⚠ Statement inconsistency ($X.XX)`
- `⚠ Missing balance data`
- `⚠ Summary mismatch ($X.XX)`
- `⚠ Parser warning`
- `⚠ Review category`
- `ℹ Manual override applied`

## Governance rule

Any new exception wording used in production must be added here before release.
