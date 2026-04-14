# Versioning Policy

## Tag schemes

Two tag schemes are in use.

### Baseline tags

Used for the initial controlled commit establishing the repository baseline.
These are one-time tags that mark the starting point of version history.

- `bank-v{N}-baseline` — initial banking parser version committed
- `amex-v{N}-baseline` — initial AMEX parser version committed
- `suite-baseline-{yyyy-mm-dd}` — combined suite baseline for the repository as a whole

Example: `bank-vN-baseline`, `amex-vN-baseline`, `suite-baseline-{yyyy-mm-dd}`

### Release tags

Used for all releases after the initial baseline. Follow semantic versioning.

- `bank-vMAJOR.MINOR.PATCH`
- `amex-vMAJOR.MINOR.PATCH`
- `suite-vMAJOR.MINOR.PATCH`

Example: `bank-vN.M.P`, `amex-vN.M.P`

A `suite-v` tag is appropriate when both parsers are released together or when
shared infrastructure changes (test runners, policy docs, release process) warrant
a combined tag.

---

## Version increment meaning

### MAJOR
Breaking change in output structure, column layout, or review workflow that
requires reviewer awareness before using new output for accounting purposes.

### MINOR
New feature, materially improved parsing behaviour, or new validation coverage.
Output structure is backward compatible.

### PATCH
Bug fix, documentation correction, or non-structural improvement.
No output structure change.

---

## Production run rule

Production accounting runs must use a tagged release, not an ad hoc local
working copy. The git commit hash used for a run should be recorded in the
run log and review checklist.
