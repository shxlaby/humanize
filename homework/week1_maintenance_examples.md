# Week 1: Maintenance examples

These are examples identified from the upstream repository and its current
configuration; they are not claims that this coursework changed each area.

| Category | Change requested | Risk | One way to verify |
| --- | --- | --- | --- |
| Corrective | Upstream bug [#270](https://github.com/python-humanize/humanize/issues/270) reports that Romanian ordinal translations cannot express the number-dependent forms described by the reporter. Make the ordinal messages translatable with the required value/context. | An incomplete localization change could still produce grammatically incorrect forms or regress other locales. | Add focused Romanian ordinal tests for the reported examples and run the complete localization test suite. |
| Adaptive | Keep the package compatible with its declared Python range: `requires-python = ">=3.11"`, with classifiers and tox environments currently covering Python 3.11 through 3.16. | A compatibility edit could unintentionally drop supported interpreters or use syntax unavailable on the oldest supported version. | Run the configured tox environments (or CI matrix) on the supported Python versions. |
| Perfective | Improve the precision and clarity of `naturalsize` output near unit boundaries; the current tests check that rounded values such as 999999 bytes display as `1.0 MB`. | A formatting improvement could change established output for callers or make unit transitions inconsistent. | Run the `naturalsize` boundary tests in `tests/test_filesize.py`, including decimal and binary units. |
| Preventive | Add a regression test and guarded handling for integers too large to convert to `float` in `naturalsize` (the Week 7 issue in this project). | Large-number handling could mishandle the unit cap, sign, or caller-supplied format. | Verify the new huge-integer regression case and run the full test suite. |
