# finance-audit-parsers Wiki

Controlled, reviewable parsers for bank and AMEX statement PDFs.

## Pages

- [Overview](Overview.md) — purpose, goals, and repository structure
- [Running the Parsers](Running-the-Parsers.md) — how to run the banking and AMEX parsers
- [Release Process](Release-Process.md) — pre-release checklist and release steps
- [Versioning Policy](Versioning-Policy.md) — tag schemes and version increment rules
- [Exception Taxonomy](Exception-Taxonomy.md) — standard exception classes and workbook labels
- [Output Artifact Policy](Output-Artifact-Policy.md) — standard outputs and PDF snapshot guidance
- [Period Coverage Policy](Period-Coverage-Policy.md) — statement selection rules for banking and AMEX
- [Data Dictionary — Banking](Data-Dictionary-Banking.md) — column definitions for banking workbook tabs
- [Data Dictionary — AMEX](Data-Dictionary-AMEX.md) — column definitions for AMEX workbook tabs
- [Validation Rules — Banking](Validation-Rules-Banking.md) — balance formulas and validation outcomes
- [Validation Rules — AMEX](Validation-Rules-AMEX.md) — sign convention and validation outcomes
- [Fixture Pack Specification](Fixture-Pack-Spec.md) — regression fixture organization and snapshot rules
- [Fixture Naming Convention](Fixture-Naming-Convention.md) — source file and fixture naming guidance
- [Review Checklist](Review-Checklist.md) — production run review checklist

## Design principles

These parsers are built for audit-grade use:

- **Repeatable** — the same input always produces the same output
- **Traceable** — every output links back to a source statement
- **Exception-aware** — parser anomalies and statement inconsistencies are surfaced, never silenced
- **Regression-tested** — fixture snapshots lock known-good outputs
- **Release-controlled** — production runs use tagged releases, not ad hoc working copies
