# Fixture Naming Convention

This document defines fixture and source-file naming guidance for the banking and AMEX parsers.

The naming convention should improve human review and fixture organization, but parsers should
prefer statement content over filename assumptions whenever possible.

---

## Core rule

Filename conventions are **recommended metadata**, not the primary source of truth.

Use statement content first for:
- card type
- statement period
- closing date
- account summary values
- account identity where extractable

Filename patterns should help:
- fixture organization
- quick identification
- regression pack readability
- manual review

---

## AMEX naming convention

### Source files

Operating convention for production source PDFs:

- `gold_yyyy-mm-dd.pdf`
- `plum_yyyy-mm-dd.pdf`

Where:
- `gold` / `plum` identifies the statement family
- date is the ISO closing date
- day is the actual statement closing day

Examples:
- `gold_2024-02-18.pdf`
- `plum_2024-02-22.pdf`

### Fixture files

Fixture PDFs follow the same `gold_` / `plum_` naming convention as source files.
Fixtures are organized by scenario using the pack folder name rather than embedding
a scenario token in the filename itself.

Examples:
- `amex/tests/fixtures/gold/gold_2024-04-03.pdf`
- `amex/tests/fixtures/plum/plum_2024-11-21.pdf`
- `amex/tests/fixtures/mixed_cardholders/gold_2024-04-03.pdf`
- `amex/tests/fixtures/mixed_cardholders/plum_2024-04-21.pdf`

### Important processing rule

For annual or period-based AMEX processing, include the **first statement of the
following year per card type** to capture carryover transactions.

Examples:
- annual 2024 Gold processing should include the first 2025 Gold statement
- annual 2024 Plum processing should include the first 2025 Plum statement

This is required because AMEX statement cycles are not calendar-month aligned.

### Missing months

The system must:
- **not fail** when months are missing
- log missing expected statement periods as exceptions when period continuity checking is enabled

This matters for monthly, quarterly, and annual reporting.

---

## Banking naming convention

### Source files

Operating convention for production source PDFs:

- `{last4}_{Type}_{yyyy-mm-dd}.pdf`

Where:
- `last4` = last four digits of account number
- `Type` = Checking / Savings
- date = statement closing date, typically calendar month end

Examples:
- `{last4}_Checking_2024-03-31.pdf`
- `{last4}_Checking_2024-04-30.pdf`

### Fixture files

Fixture PDFs follow the same naming convention as source files.
Fixtures are organized by scenario using the pack folder name.

Examples:
- `banking/tests/fixtures/clean/{last4}_Checking_2024-03-31.pdf`
- `banking/tests/fixtures/edge_cases/{last4}_Checking_2024-01-31.pdf`
- `banking/tests/fixtures/inconsistencies/{last4}_Checking_2024-04-30.pdf`

### Important banking rule

The banking parser does not require filename naming to function.

If a PDF is inside the ZIP and parseable, it will be processed even if:
- the filename is nonstandard
- the account type token is missing
- the date token is missing

Filename metadata is useful but optional.

---

## Governance rule

Parser behavior must not depend solely on filename naming conventions if the statement
contents can identify the document correctly.
