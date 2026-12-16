# Week 8: Issue and PR review practice

## Fork issue

Created [issue #1](https://github.com/shxlaby/humanize/issues/1) in
`shxlaby/humanize`:

- Problem: `naturalsize(10**400)` raises `OverflowError`.
- Expected behavior: scientific notation with the largest available suffix.
- Acceptance criteria: default output, custom precision, and full test suite.

## Fix PR

Opened and merged [PR #5](https://github.com/shxlaby/humanize/pull/5) into the
fork's `main`. The PR includes the Week 7 fix and closes issue #1.

## Draft review comments (not posted)

Target: [PR #560, “Reject boolean values in numeric formatters”](https://github.com/python-humanize/humanize/pull/560).

1. **Correctness:** In `naturalsize`, the new guard rejects booleans even though
   `bool` is a subclass of `int`. Could the `value` argument documentation
   explicitly mention this exception so callers understand why `True` now
   raises `TypeError`?
2. **Testing:** The parameterized cases cover `True` and `False` directly.
   Could you also include an optional-argument case, such as
   `naturalsize(True, binary=True)`, to pin that the rejection is consistent
   when a formatting mode is selected?
3. **Optional maintainability suggestion:** The same guard and error message
   are repeated across six functions. Would a small shared helper or constant
   help prevent the validation policy from drifting between formatters?
