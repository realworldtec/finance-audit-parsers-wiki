# Overview

## Purpose

This repository maintains audit-grade parsing workflows for bank and AMEX statement PDFs.

The core goals are:

- repeatable parsing
- traceable outputs
- controlled exceptions
- regression testing
- documented review workflow
- release discipline

## Repository structure

```
banking/     — bank statement parser, tests, fixture PDFs, and banking-specific docs
amex/        — AMEX parser, tests, fixture PDFs, and AMEX-specific docs
shared/      — cross-cutting standards, policies, release process, and review controls
```

## Current state

Both parsers are in production use with a fully operational test infrastructure.

- Parser scripts are in `banking/parser/` and `amex/parser/`
- Fixture PDFs are locked in the appropriate fixture pack folders
- Snapshot JSON files are committed alongside each fixture
- Test runners are at `banking/tests/` and `amex/tests/`

## Banking parser

Parses monthly bank statement PDFs into a controlled workbook and supporting outputs.

Design goals:
- parse credits, debits, and checks
- preserve source traceability
- validate statement balances
- identify statement inconsistencies
- support monthly review

## AMEX parser

Parses American Express Gold and Plum statement PDFs into an accountant-friendly annual workbook.

Design goals:
- support Gold and Plum layouts
- preserve cardholder and card identifier context
- separate charges, credits, and payments
- produce annual detail and payment detail
- provide statement-level account summary tabs
- support category override and merchant consensus review

**Sign convention:**
- Charges: positive
- Credits: negative
- Payments: negative

**Mixed-use merchant policy:** Some merchants are inherently ambiguous (warehouse clubs,
convenience stores, general retailers). These remain rule-based defaults with reviewer
override rather than speculative amount-based classification.
