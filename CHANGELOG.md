# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [2.0.5] - 2026-12-22

- Maintenance release, no functional change.

## [2.0.4] - 2026-11-18

### Changed

- Declared for France only (`countries: ["FR"]`): the Gladys
  catalog of an instance located elsewhere no longer lists it in its browse
  views (the search still finds it). Requires Gladys 5.3.0 or later.

## [2.0.3] - 2026-11-16

- Maintenance release, no functional change.

## [2.0.2] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [2.0.1] - 2026-11-16

- Maintenance release, no functional change.

## [2.0.0] - 2026-10-26

### Added

- First version of the Foncia integration: sign-in with the settings of the
  MyFoncia web app (my-foncia.fonciamillenium.net: Okta, PKCE, refresh token),
  account read through its GraphQL API, one Gladys device per account with its
  balance, next amount due, days until the due date, open requests to Foncia,
  new documents and days until the general assembly.
- Scene triggers: new document (filtered by type), request updated (filtered by
  status), payment due soon, general assembly announced. Only what is new fires,
  and the memory of what was seen survives a restart (`/data/foncia-state.json`).
- Scene actions: sync now (with the figures of one account as outputs) and mark
  the documents as seen.
- "Foncia account" dashboard widget: balance, amount due (0 € when nothing is
  due), last payment and new documents, connection status, next due date and
  general assembly, latest documents, sync and mark-as-seen buttons. A dash
  replaces a figure only when MyFoncia could not be read.
- Configuration buttons: test the connection, sync now.
- Every text in English, French, German and Spanish, user documentation in the
  four languages.
- Cloud transport badge on every account device.
- CI (Prettier, ESLint, tests on Node 22 and 24, store checks, Docker build),
  UI-driven Release workflow, GitHub Releases and Dependabot.
- `SECURITY.md` and `CLAUDE.md`.

### Fixed

- Requests shown as "Traitée" or "Clôturée" on MyFoncia, or finished or
  cancelled, no longer count as open.
- Documents are read again: MyFoncia refused the query (HTTP 400). They are
  now read per document category, like the web app does (the four most
  recently fed categories at each sync); one category refused no longer hides
  the others, and a refused query logs the reasons given by MyFoncia.
- A document is "new" only when it is more recent than the newest one already
  seen: an old document listed for the first time fires nothing.
- Amounts are read in euros: MyFoncia sends cents, so the balance, the amount
  due and the last payment were 100 times too high.

[Unreleased]: https://github.com/prohand/gladys-foncia/compare/v2.0.5...HEAD
[2.0.5]: https://github.com/prohand/gladys-foncia/compare/v2.0.4...v2.0.5
[2.0.4]: https://github.com/prohand/gladys-foncia/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/prohand/gladys-foncia/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/prohand/gladys-foncia/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/prohand/gladys-foncia/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/prohand/gladys-foncia/releases/tag/v2.0.0
