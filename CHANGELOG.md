# Changelog

## Unreleased

### Changed

- Refresh the published package set with `Livt.Base 1.3.0` and
  `Livt.Collections 1.4.5`.
- Use `Livt.ML 1.6.3`, the latest available registry release, in place of the
  unpublished `1.6.4` dependency pin.

## 1.2.4

### Changed

- Update the package set to `Livt.Math 1.7.3` for improved handling of invalid
  input cycles in the unsigned division pipeline.
- Include `Livt.ML 1.6.4` and `Livt.Signal 0.1.4` so direct and transitive
  arithmetic dependency versions agree.
- Other package pins and public APIs remain unchanged.

## 1.2.3

### Changed

- Update the package set to `Livt.Collections 1.4.4` and `Livt.IO 1.8.3` for
  aligned asynchronous FIFO and MII transfer timing.
- Include `Livt.ML 1.6.3`, `Livt.Net 1.4.3` and `Livt.Signal 0.1.3` so direct
  and transitive dependency versions agree.
- Include the `Livt.Bus 2.0.2` maintenance release. Other package pins remain
  unchanged.

## 1.2.2

### Changed

- Update the package set to `Livt.Collections 1.4.3` and `Livt.IO 1.8.2` for
  aligned FIFO transfer timing and buffered UART admission.
- Include `Livt.ML 1.6.2`, `Livt.Net 1.4.2` and `Livt.Signal 0.1.2` so direct
  and transitive dependency versions agree. Other package pins are unchanged.

## 1.2.1

### Changed

- Pin the newly prepared patch releases of the standard-library packages and
  the published `Livt.Math 1.7.2`.
- Publish package discovery metadata, this README, the changelog, and the MIT
  license. The meta-package remains a dependency bundle without production
  source components.

## 1.2.0

- Introduced the standard-library meta-package with a pinned package set and
  combined compatibility test.
