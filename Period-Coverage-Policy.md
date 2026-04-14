# Period Coverage Policy

This document defines how statement sets are selected and validated for reporting periods.

---

## Purpose

Different statement families have different period behavior:

- Banking statements are usually calendar-month aligned.
- AMEX statements are cycle-based and can close on any day of month.

This policy prevents silent omissions while avoiding unnecessary hard failures.

---

## Banking period coverage

### Expected behavior
Bank statements are typically monthly and aligned to calendar month end.

Examples:
- 2024-01-31
- 2024-02-29
- 2024-03-31

### Coverage rule
For annual processing:
- include all statements whose closing dates fall within the target year

### Missing months
If one or more months are missing:
- do not hard fail
- log a `PARSER_WARNING` or period-coverage warning
- report missing months explicitly

Example:
`2024 | BANKING_PERIOD_GAP | Missing statements for 2024-06 and 2024-07`

---

## AMEX period coverage

### Expected behavior
AMEX statements are cycle-based and not aligned to calendar months.

Gold and Plum may have different closing days.

Examples:
- Gold may close on the 18th
- Plum may close on the 22nd

### Annual processing rule
For annual processing, include:
- all statements whose closing dates fall in the target year
- **plus the first statement of the following year for each card type**

This is required to capture carryover transactions that belong to the reporting year.

### Example
For 2024 processing:
- include all 2024 Gold statements
- include all 2024 Plum statements
- include first 2025 Gold statement
- include first 2025 Plum statement

### Missing statements
If expected cycles are missing:
- do not hard fail
- log the gap
- allow output generation
- require reviewer acknowledgment

Example:
`2024 | AMEX_PERIOD_GAP | Gold statement missing between 2024-07-18 and 2024-09-18`

---

## Quarterly and monthly reporting

This policy also applies to:
- monthly runs
- quarterly runs
- trailing-period runs

For AMEX:
- period selection must follow cycle coverage, not just month number

For Banking:
- period selection can follow calendar month boundaries unless statement evidence indicates otherwise

---

## Review requirement

All production runs should include a period-coverage section in the log stating:
- expected periods
- found periods
- missing periods
- carryover statements included

---

## Governance rule

Missing statements should create reviewable exceptions, not silent omissions and not unnecessary hard failures.
