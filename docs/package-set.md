# Livt 1.3.0 Package Set

This release aligns the meta-package version with the Livt 1.3.0 compiler.
The dependency pins are unchanged from Livt 1.2.6; individual library versions
remain independent of the meta-package and compiler release numbers.

The authoritative release pins are in [livt.toml](../livt.toml):

| Package | Version |
|---|---|
| Livt.Base | 1.3.0 |
| Livt.Bus | 2.0.2 |
| Livt.Collections | 1.4.6 |
| Livt.Crypto | 1.0.5 |
| Livt.IO | 1.9.3 |
| Livt.Math | 1.7.4 |
| Livt.ML | 1.6.6 |
| Livt.Net | 1.4.6 |
| Livt.Signal | 0.1.5 |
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

Before publishing Livt 1.3.0:

1. Use the Livt 1.3.0 toolchain for release verification.
2. Confirm that every pinned dependency version is available in the registry.
   Unchanged dependencies do not need to be republished for this release.
3. Run `make sync` to synchronize the published package set and refresh
   `livt.lock` if needed.
4. Run `make test` to verify the pinned packages and combined compatibility test.
5. Review and commit the manifest, release documentation, and any lock-file
   changes before publishing the meta-package.

Workspace verification uses sibling sources and is not a substitute for these
registry-based checks. Unpublished versions cannot have registry lock hashes yet.

Package-specific tests stay with their packages; this repository orchestrates them
and owns cross-package compatibility tests. Compiler-language regressions belong
in livt-gen-vhdl-verification with minimal fixture-owned models.

Before publishing: select available package versions deliberately, run the pinned
suite, promote applicable workspace-only compatibility tests, and update the
manifest, README table and this document together. No production components belong
in this meta-package.
