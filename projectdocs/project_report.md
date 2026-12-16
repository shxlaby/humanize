# Project report: Software Maintenance and Evolution

## Project summary

`humanize` is a Python library of localized utilities that turn values such as
numbers, dates, durations, and byte counts into human-readable strings. It was
chosen for this maintenance exercise because its public formatting functions
have observable output, clear unit boundaries, and a focused pytest suite. The
target was `humanize.naturalsize`, which formats byte counts with decimal,
binary, or GNU-style units.

## Baseline

- Repository: `python-humanize/humanize`, maintained in the `shxlaby/humanize`
  fork (`origin`); `upstream` points to `python-humanize/humanize`.
- Starting commit: `14c36545fde4ae3798ea1a54010d14672e149f4c`.
- Environment: Python 3.12.3, Ubuntu 24.04.
- Setup: created `.venv`, installed tox as directed by the contribution guide,
  and ran `.venv/bin/tox -e py`. Tox installed the project test extras, Babel,
  compiled translations, and ran pytest.
- Initial result: **908 passed, 2 skipped**, as shown in the saved baseline
  run.
- The upstream `docs/` directory was present and left unchanged.

The complete baseline run is saved in
[baseline_tests.txt](./evidence/baseline_tests.txt).

## Timeline

| Week | Branch(es) | Commits / outcome | Evidence |
| --- | --- | --- | --- |
| 1 | `coursework-foundation` | `cd41bb5` — maintenance examples based on upstream issue #270, Python support, and `naturalsize` behavior. | [Week 1 file](../homework/week1_maintenance_examples.md) |
| 2 | `coursework-foundation` | `9c8d5ba` — Git status/log transcript; the staging explanation remains a student placeholder. | [Status](./evidence/week2_git_status.txt), [log](./evidence/week2_git_log.txt) |
| 3 | `week3-maintenance-commits`; published as `week3-maintenance-publish` | Local commits `06696e0`, `eb1ba69`, `65857ee`; published commits `14f2ead`, `b72a16c`, `d8fe878`, merged in fork PR #2. | [Commit diffs and drafts](../homework/week3_commits.md) |
| 4 | `week4-feature-a`, `week4-feature-b`, then local `main` | `a7f20d8`, `f3e9f99`; merges `8934307`, `b63892e`. A same-line conflict was resolved and the full suite passed. | [Commands and diagram](../homework/week4_branching.md), [diagram](./evidence/week4_branch_diagram.txt), [post-conflict tests](./evidence/week4_postconflict_tests.txt) |
| 5 | `week5-aa-tests`; published as `week5-aa-tests-publish` | Local commits `e7c8e5f`, `571b640`; published commit `3cae8ef`, merged in fork PR #3. | [Verbose pytest output](./evidence/week5_pytest_verbose.txt) |
| 6 | `week6-parametrized`; published as `week6-parametrized-publish` | Local commits `1afd0a6`, `09a36af`; published commit `5748fab`, merged in fork PR #4. | [Parametrized cases](../homework/week6_parametrized_explanation.md) |
| 7 | `fix/large-integer-naturalsize`; published as `fix/large-integer-naturalsize-publish` | Local commits `f280f23`, `ec5902f`, `ba7c4a9`; published commits `112390b`, `0687d9c`, merged in fork PR #5. | [Bug report](../homework/week7_bug_report.md), [open bug list](./evidence/week7_upstream_open_bugs.txt), [failing test](./evidence/week7_failing_test.txt), [passing tests](./evidence/week7_passing_tests.txt), [passing suite](./evidence/week7_passing_suite.txt) |
| 8 | `fix/large-integer-naturalsize-publish`; `coursework-evidence-publish` | Created fork issue [#1](https://github.com/shxlaby/humanize/issues/1); merged fix PR [#5](https://github.com/shxlaby/humanize/pull/5). Coursework/evidence commit `6da5569` merged in fork PR #6. Draft review comments for upstream PR #560 were saved but not posted. | [Issue/PR and drafts](../homework/week8_issue_pr_reviews.md) |
| Report | `project-report-publish` | This report is committed separately and merged through a fork PR. | This file and the linked `projectdocs/evidence/` outputs |

The original local coursework history was retained. GitHub rejected its first
push because those commits carried the private email configured in the initial
Git identity. To keep that address private without rewriting history, separate
publish branches were created with the account's GitHub noreply address; their
commits and PRs are identified above.

## Maintenance analysis

| Change made | Category | Risk |
| --- | --- | --- |
| Clarified that the `naturalsize` input is a number of bytes rather than only an integer. | Perfective | Documentation could overstate accepted input types; the full suite verifies no runtime change. |
| Added zero-byte and custom-format boundary regression tests. | Preventive | An incorrect expected string could lock in a regression; the tests were checked against existing behavior. |
| Added Arrange/Act/Assert cases for zero, one byte, and three bytes. | Preventive | Tests may encode a user-visible output contract; expected strings match the existing implementation. |
| Added parameterized cases for zero, negative, large float-representable values, and fractional bytes. | Preventive | Sign, suffix cap, and fractional truncation are product-visible; the Week 6 file records these choices and reasons. |
| Fixed the `OverflowError` for integer byte counts beyond float range. | Corrective | Scientific notation and custom-format behavior needed an explicit expected result; the fix is isolated to the integer overflow fallback and regression-tested. |

No adaptive source change was made. Python-version compatibility was analyzed
as a maintenance example in Week 1. Coursework-only files and the Week 4 merge
exercise do not change package behavior.

## Bug-fix story

At the Week 7 base commit,
`humanize.naturalsize(10**400)` raised `OverflowError: int too large to convert
to float` at the initial `float(value)` conversion. The regression test was
written and run first; it failed while the rest of the suite had 917 passing
and 2 skipped tests. The expected output was confirmed as `1.0e+370 QB`.

The fix catches only `OverflowError` from conversion of an integer input,
scales it with `Decimal`, and formats the result in scientific notation using
the largest available suffix. It preserves custom floating-point precision;
for example, `format="%.2f"` produces `1.00e+370 QB`. Ordinary values continue
through the existing float path.

The focused regression tests passed (**2 passed**), and the complete suite
finished with **919 passed, 2 skipped**. No regressions were found; the final
full-suite output is saved in
[final_full_suite.txt](./evidence/final_full_suite.txt).

Evidence: [failing focused run](./evidence/week7_failing_test.txt),
[failing full suite](./evidence/week7_failing_suite.txt),
[passing focused run](./evidence/week7_passing_tests.txt), and
[passing full suite](./evidence/week7_passing_suite.txt).

## Reflection

<!-- Write your reflection here. -->
