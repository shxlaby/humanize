# Week 6: Parametrized test explanation

The test `test_naturalsize_edge_cases` in `tests/test_filesize.py` uses one
`pytest.mark.parametrize` declaration with four inputs. No fixture is needed:
each case calls the same pure function with no repeated setup.

| Input | Expected output | Case rationale | Product decision? |
| --- | --- | --- | --- |
| `0` | `0 Bytes` | Covers the empty byte count and the base-unit plural. | Yes: this preserves the existing explicit zero representation. |
| `-1024` | `-1.0 kB` | Ensures a negative size keeps its sign while using the decimal base and suffix. | Yes: retaining a sign rather than taking an absolute value is user-visible behavior; the test locks in the current behavior. |
| `3 * 10**34` | `30000.0 QB` | Exercises a very large but float-representable integer; the current suffix table ends at QB, so the value remains expressed in that unit. | Yes: the suffix cap and displayed magnitude are caller-visible. This case stays within the current float conversion range. |
| `1.5` | `1 Bytes` | Covers a fractional byte and protects the function's current integer truncation below the first unit. | Yes: rounding versus truncation is a public behavior choice; this test records current truncation, not a new rounding policy. |

The separate Week 7 case concerns integers too large to convert to `float`.
Its scientific-notation output was chosen after confirming the expected behavior.
