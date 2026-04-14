# Release Process

This document defines the controlled release process for both parsers.

---

## Pre-Release Checklist

### Code
- [ ] All changes committed to the working branch
- [ ] Parser version comment updated in the script if behavior changed
- [ ] No untracked production code changes remain

### Fixtures and snapshots
- [ ] Required fixture PDFs are present in all relevant packs
- [ ] Snapshots reflect the current parser output (`test_runner.py --generate-snapshots`)
- [ ] Any snapshot changes have been reviewed and are intentional
- [ ] Updated snapshot files are committed

### Tests
- [ ] `python banking/tests/test_runner.py` passes with exit code 0
- [ ] `python amex/tests/test_runner.py` passes with exit code 0
- [ ] Any intentional output changes are understood and documented

### Docs
- [ ] `README.md` updated if parser behavior or repo structure changed
- [ ] `CHANGELOG.md` updated with this release entry
- [ ] New exception types reflected in `shared/docs/EXCEPTION_TAXONOMY.md`
- [ ] Review checklists updated if the review process changed

---

## Release Steps

1. Run both fixture test suites and confirm they pass.
2. If snapshot values changed intentionally, commit updated snapshots.
3. Update `CHANGELOG.md` with the release entry.
4. Commit all release changes.
5. Create annotated git tags:
   ```
   git tag -a bank-vX.Y.Z -m "bank-vX.Y.Z release description"
   git tag -a amex-vX.Y.Z -m "amex-vX.Y.Z release description"
   ```
6. Push branch and tags to the private repository.
7. Use the tagged release for production runs.

---

## Production Run Rule

Production accounting runs must use a tagged release, not an ad hoc local
working copy. Record the git tag and commit hash in the run log.
