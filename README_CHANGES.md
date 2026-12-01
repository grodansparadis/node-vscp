# Changes in node-vscp

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- No changes since the last release.

## v1.3.1 - 2026-12-01

- Updated vulnerable development dependencies for js-yaml, glob,
  minimatch, and serialize-javascript.
- Fixed the vulnerable cross-spawn dependency.
- Pinned ini to the latest compatible v6 release.
- Excluded archived package tarballs from the npm release.

## v1.3.0 - 2026-08-26

- Updated to align with latest spec (2f3ae64)
- Protected readValue (ba3be8f)
