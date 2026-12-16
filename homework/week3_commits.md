# Week 3: Focused commits

Branch: `week3-maintenance-commits`

## `git log --oneline`

```text
65857ee Test custom-format size rounding boundary
eb1ba69 Test zero-byte naturalsize output
06696e0 Clarify naturalsize value documentation
```

## Commit diffs and draft explanations

### `06696e0 Clarify naturalsize value documentation`

```diff
-        value (int, float, str): Integer to convert.
+        value (int, float, str): Number of bytes to convert.
```

Draft explanation (edit me): The argument accepts integers, floats, and numeric
strings, so describing it only as an integer was inaccurate. I updated the
docstring to describe the input as a byte count without changing runtime behavior.

### `eb1ba69 Test zero-byte naturalsize output`

```diff
+def test_naturalsize_zero() -> None:
+    assert humanize.naturalsize(0) == "0 Bytes"
```

Draft explanation (edit me): I added a focused regression test for the empty
byte count. It confirms the existing public output for zero remains explicit
and pluralized.

### `65857ee Test custom-format size rounding boundary`

```diff
+def test_naturalsize_custom_format_rounding_at_unit_boundary() -> None:
+    assert humanize.naturalsize(999_500, format="%.0f") == "1 MB"
```

Draft explanation (edit me): This test covers a unit transition after a
zero-decimal custom format rounds the kilobyte mantissa up to 1000. It protects
the current behavior that carries the rounded value into the next unit.
