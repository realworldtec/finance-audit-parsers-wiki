# Output Artifact Policy

This document defines standard outputs for controlled parser runs.

---

## Core outputs

### Structured workbook
Primary review artifact.

### CSV
Optional machine-friendly export when the parser supports it.

### Log
Required.

Logs should include:
- parser version
- source files processed
- row counts
- extracted statement periods
- exceptions
- coverage notes
- reconciliation notes

---

## User-facing snapshot logs

If snapshot logs are exposed to end users or reviewers outside the working environment, **PDF is the preferred format**.

### Why PDF
- fixed layout
- easy review and sharing
- print-ready
- resistant to accidental editing
- better for signoff packets

### Recommendation
For controlled releases, generate:

- workbook (`.xlsx`)
- raw log (`.log` or `.txt`)
- reviewer snapshot log (`.pdf`)

The PDF snapshot should be treated as the presentation artifact, while the raw text log remains the system artifact.

---

## Minimum PDF snapshot contents

### Header
- parser
- version
- git commit
- run date/time
- operator
- reporting period

### Input summary
- ZIP files processed
- PDFs found
- card types / accounts represented

### Period coverage
- expected periods
- found periods
- missing periods
- carryover statements included

### Reconciliation summary
- balanced statements
- statement inconsistencies
- missing balance data
- unresolved warnings

### Review queue
- uncategorized items count
- manual overrides count
- statements needing follow-up

---

## Governance rule

If a log is intended for human review or archival signoff, PDF is the preferred exposed artifact.
