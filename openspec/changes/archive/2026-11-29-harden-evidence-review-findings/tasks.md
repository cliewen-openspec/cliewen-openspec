- [x] 1. Invalidate the previous combined report when given too few sources. Verify EVID-003.
- [x] 2. Preserve scope and exit code 2 when checking an invalid report. Verify EVID-004.
- [x] 3. Derive capability names from specification paths. Verify EVID-004 and run the full suite.

The composition regression first reproduced a passing report left behind after an invocation with only one input. After the fix, the report was absent and a separate check reported missing evidence. The scope regressions verified exit 2 with an unavailable assessment for broken JSON and an invalid result row. A nested notes-only directory did not appear in the capability lists. Both focused tests, strict OpenSpec validation, and the documentation build passed.
