# Tests Passed: 1.3.0

**Date:** 2026-11-08T11:31:09Z
**Commit:** b487205c5b98c80664ffb757297de1d6ef1648ec
**Tracked changes at run time:** 1

| Gate | Result |
|---|---|
| composer install | pass |
| composer validate --strict | pass |
| composer run check | pass |
| version consistency | pass |
| build (composer run build) | pass |
| Plugin Check | not run locally (no plugin-check script); CI runs it on the built zip |
| PHPUnit (npm test) | SKIPPED: wp-env not running (--no-wp-env); CI tests job is the gate |

PHPUnit summaries:


Full output: tests.log (not committed).
