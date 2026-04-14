# Expected Output Snapshot Specification

Defines how expected outputs are stored for regression testing.

## Purpose
Ensure parser changes do not silently break outputs.

## What to Capture

For each fixture:

- row_count
- total_credits
- total_debits
- net
- opening_balance
- closing_balance
- validation_status

## Format

JSON example:

{
  "fixture": "{account}_{type}_{yyyy-mm}",
  "row_count": 125,
  "credits": 10000.00,
  "debits": 8000.00,
  "net": 2000.00,
  "opening": 5000.00,
  "closing": 7000.00,
  "validation": "BALANCED"
}

## Rule

Snapshots are locked after validation.

Changes must be:
- explained
- documented in CHANGELOG
