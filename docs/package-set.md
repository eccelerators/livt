# Livt 1.2.4 Package Set

The authoritative release pins are in [livt.toml](../livt.toml):

| Package | Version |
|---|---|
| Livt.Base | 1.3.0 |
| Livt.Bus | 2.0.2 |
| Livt.Collections | 1.4.5 |
| Livt.Crypto | 1.0.5 |
| Livt.IO | 1.8.3 |
| Livt.Math | 1.7.3 |
| Livt.ML | 1.6.3 |
| Livt.Net | 1.4.3 |
| Livt.Signal | 0.1.4 |
| Livt.Utils | 1.1.1 |

## Verification modes

- `make test`: pinned package suites and the released combined compatibility test.
- `make test-integration`: only that combined compatibility test.
- `make test-workspace`: all sibling package suites in an isolated source snapshot,
  followed by combined compatibility and the current iterator API checks.
- `make test-workspace-integration`: only the combined workspace checks.
- `make test-workspace-iterators`: focused Base/Collections compatibility with
  separate reports, useful when investigating iterator failures.

Workspace mode does not change the release pins and does not establish that a
published bundle is compatible. It records source versions, Git revisions and dirty
status in its report directory. A dirty workspace remains a development snapshot,
not an immutable released dependency set.

## Ownership and release checklist

All direct pins above are published registry versions, checked on 7 December 2026.
Use the published ML 1.6.3 release until a newer version is available.
Publish the Livt 1.2.4 bundle only after verifying the resolved package set.

Package-specific tests stay with their packages; this repository orchestrates them
and owns cross-package compatibility tests. Compiler-language regressions belong
in livt-gen-vhdl-verification with minimal fixture-owned models.

Before publishing: select available package versions deliberately, run the pinned
suite, promote applicable workspace-only compatibility tests, and update the
manifest, README table and this document together. No production components belong
in this meta-package.
