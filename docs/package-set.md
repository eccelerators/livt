# Livt 1.2.6 Package Set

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

The package set includes prepared releases. Before publishing Livt 1.2.6:

1. Publish Livt.IO 1.9.3. Livt.Base 1.3.0, Livt.Collections 1.4.6, and
   Livt.Math 1.7.4 are already available from the registry.
2. Publish Livt.ML 1.6.6 and Livt.Net 1.4.6 after IO. Publish Livt.Signal 0.1.5;
   it does not depend on IO and can be published independently.
3. Run `livt sync` in each consumer package after its dependencies are published
   and commit the refreshed lock files before publishing those consumers.
4. Run `make sync` to regenerate this package's `livt.lock` using published hashes.
5. Run `make test` to verify the pinned packages and combined compatibility test.
6. Commit the refreshed lock file before publishing the meta-package.

Workspace verification uses sibling sources and is not a substitute for these
registry-based checks. Unpublished versions cannot have registry lock hashes yet.

Package-specific tests stay with their packages; this repository orchestrates them
and owns cross-package compatibility tests. Compiler-language regressions belong
in livt-gen-vhdl-verification with minimal fixture-owned models.

Before publishing: select available package versions deliberately, run the pinned
suite, promote applicable workspace-only compatibility tests, and update the
manifest, README table and this document together. No production components belong
in this meta-package.
