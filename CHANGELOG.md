# Changelog

Notable changes to `null`. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 1.0.1 — 2026-12-12

No change to the API or to behaviour.

### Changed

- The README drops the Go Report Card badge and ships a smaller preview image.
- The test dependency `testify` moves to v1.12.1; the module still has no dependency outside its tests.
- Maintenance of the build tooling (linter profile, pinned tools through `mise`, CI workflows).

## 1.0.0 — 2026-08-04

Initial release: `Null[T]`, a two-state value container without codecs.
