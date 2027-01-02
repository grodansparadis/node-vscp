# Changes in node-vscp

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

## v1.3.5 - 2027-01-02

- Release workflow: a pushed version tag runs the tests, packs and checks the npm package and makes the GitHub release with this file's section as its notes
- `setFromString()` reads events in the format of VSCP daemons before 14 (12.x, for instance), which have no date/time field: `head,class,type,obid,timestamp,GUID,data...`. The GUID was read from the first data byte (node-red-contrib-vscp-tcp #3); with 1.3.x such an event threw an error instead. The time the event is read is used as its date/time

## v1.3.4 - 2026-12-29

- Docs: link to the documentation at the top of the README
- package-lock.json: node-vscp-class 1.0.25 and node-vscp-type 1.0.24 (CLASS1.ENERGY_STATUS definitions)

## v1.3.3 - 2026-12-01

- `Event` has `class` and `type` accessors (the JSON schema names) next to
  `vscpclass`/`vscptype` and the deprecated `vscpClass`/`vscpType`.

## v1.3.2 - 2026-12-01 (tagged, not published to npm; included in 1.3.3)

- `toJSONObj()` writes the VSCP JSON event schema: `class`/`type` instead of
  `vscpclass`/`vscptype` (which neither the old nor the new schema has).
- New `Event.toJSON()`, so `JSON.stringify(event)` works and gives the same
  schema (it threw "Do not know how to serialize a BigInt").
- A `timestamp_ns` written as a JSON number is read without losing precision.
- `setFromString()` also accepts an event in JSON form (old or new schema).
- `getAsString()`/`toJSONObj()` handle a `timestamp_ns` held as a hex string,
  as `convertCanMsgToEvent()` returns it (they wrote `0x0x...`).
- Replaced the external README logo with a locally included, attributed VSCP logo.

## v1.3.1 - 2026-12-01

- Updated vulnerable development dependencies for js-yaml, glob,
  minimatch, and serialize-javascript.
- Fixed the vulnerable cross-spawn dependency.
- Pinned ini to the latest compatible v6 release.
- Excluded archived package tarballs from the npm release.
- Fixed: node-vscp-class is now a runtime dependency (^1.0.24). It was only a
  devDependency, so `require('node-vscp')` failed with "Cannot find module
  'node-vscp-class'" in projects that did not install it themselves.
- node-vscp-type devDependency updated to ^1.0.23.
- Excluded local .codacy config from the npm package and git.

## v1.3.0 - 2026-08-26

- Updated to align with latest spec (2f3ae64)
- Protected readValue (ba3be8f)
