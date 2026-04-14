# Running the Parsers

## Prerequisites

- Python 3 installed
- Required dependencies installed (see `requirements.txt` in each parser folder)
- Statement PDFs available in the expected format

## Running the banking parser

```
cd banking/tests
python test_runner.py
```

For production use, run the parser script directly from `banking/parser/`.
See the parser script for command-line arguments and input requirements.

## Running the AMEX parser

```
cd amex/tests
python test_runner.py
```

For production use, run the parser script directly from `amex/parser/`.
See the parser script for command-line arguments and input requirements.

## Running tests

Both test runners exit non-zero on any failure and must be run before every
production release.

```
# Banking tests
python banking/tests/test_runner.py

# AMEX tests
python amex/tests/test_runner.py
```

## Regenerating snapshots

Run with the `--generate-snapshots` flag to regenerate expected output snapshots
after an intentional parser change:

```
python test_runner.py --generate-snapshots
```

Regenerated snapshots must be reviewed before committing. Any change to snapshot
values must be documented in `CHANGELOG.md`.

## Production run rule

Production accounting runs must use a tagged release, not an ad hoc local working copy.
Record the git tag and commit hash in the run log.

See [Release Process](Release-Process.md) and [Versioning Policy](Versioning-Policy.md).

## Banking statement input

Banking statements are provided as ZIP files containing monthly PDF statements.

Source file naming convention: `{last4}_{Type}_{yyyy-mm-dd}.pdf`

Examples:
- `{last4}_Checking_2024-03-31.pdf`
- `{last4}_Checking_2024-04-30.pdf`

The parser does not depend on filename conventions — if a PDF is inside the ZIP
and parseable, it will be processed regardless of filename format.

## AMEX statement input

AMEX statements are provided as individual PDF files, one per statement cycle.

Source file naming convention: `{cardtype}_{yyyy-mm-dd}.pdf`

Examples:
- `gold_2024-02-18.pdf`
- `plum_2024-02-22.pdf`

For annual processing, include the first statement of the following year for each
card type to capture carryover transactions. See [Period Coverage Policy](Period-Coverage-Policy.md).
