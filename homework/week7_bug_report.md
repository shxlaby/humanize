# Week 7: Bug report

## Title

`naturalsize` raises `OverflowError` for very large integer byte counts

## Environment

- Python: 3.12.3
- Commit where reproduced: `7edcd532a9cad5f56eab579daaaf72142341f2ed`
- OS: Ubuntu 24.04

## Open bugs considered

The upstream `gh issue list --repo python-humanize/humanize --label bug`
result at review time was [#270, “Impossible to translate to Romanian”](https://github.com/python-humanize/humanize/issues/270).
I selected the independently reproducible `naturalsize` integer overflow
instead because it directly exercises the project target function.

## Steps to reproduce

1. Import `humanize`.
2. Call `humanize.naturalsize(10**400)`.

## Expected

Return a readable scientific-notation value using the largest available suffix:
`1.0e+370 QB`.

## Actual

The call raises `OverflowError: int too large to convert to float` before
formatting the value.

## Evidence

- [Failing regression test](../projectdocs/evidence/week7_failing_test.txt)
- [Failing full suite](../projectdocs/evidence/week7_failing_suite.txt)
- [Open upstream bug list](../projectdocs/evidence/week7_upstream_open_bugs.txt)
- [Passing regression tests](../projectdocs/evidence/week7_passing_tests.txt)
- [Passing full suite](../projectdocs/evidence/week7_passing_suite.txt)

The fix uses decimal arithmetic for integer values outside float range and
formats them in scientific notation while retaining supported floating-point
format specifiers and the existing highest-unit cap.

## Severity

Low: ordinary sizes are unaffected, but valid large integer inputs fail rather
than produce a human-readable result.
