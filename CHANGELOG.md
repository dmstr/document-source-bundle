<!-- file generated with AI assistance: Claude Code - 2026-11-25 17:00:37 UTC -->

# Changelog

All notable changes to this bundle. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [SemVer](https://semver.org/) and come from the Git tags.

## [Unreleased]

### Changed

- README restructured into Introduction, Installation, Configuration, Usage and Features; the details moved to `docs/` (configuration, connection type, console commands, selection, import port, security, upgrading, development).
- Docblocks and the descriptions in `filesystem.schema.json` describe the import port and the selection in generic terms instead of the terms of one consuming application. No code, property or schema rule changed.

## [0.2.1] - 2026-12-15

### Changed

- Requires `dmstr/openapi-json-schema-bundle` `^0.7.0`; `^0.6` is no longer allowed. It installs next to `dmstr/api-configuration-bundle` only from the release of that bundle that allows 0.7 as well. The bundle's own code is unchanged: it does not call the dependency's `InputSchemaValidator`, whose exception classes changed in 0.7.0.

## [0.2.0] - 2026-12-14

Support for the current dmstr dependency lines. This is a minor release because the raised minimums drop the previous lines; the code of the bundle and its public API are unchanged.

### Changed

- **dmstr/api-configuration-bundle `^0.9` is required** (before: `^0.7`) and **dmstr/openapi-json-schema-bundle `^0.6`** (before: `^0.5`). Applications that pin api-configuration-bundle 0.7 or openapi-json-schema-bundle 0.5 stay on 0.1.0.
- Connection type, health probe, seed command and file selection behave as before: the bundle always registers the `filesystem` type, so the boolean unified schema `false` of openapi-json-schema-bundle 0.6 (no provider registered) does not apply.
- The test kernel runs against dmstr/api-platform-utils-bundle `^0.11` (require-dev, before: `^0.6`).

### Upgrade

- Run `bin/console cache:pool:clear cache.app` after the upgrade, as the changelogs of openapi-json-schema-bundle 0.6.0 and api-configuration-bundle 0.8.0 recommend: a warm `cache.app` keeps serving the unified schema built by openapi-json-schema-bundle 0.5 until `cache_ttl` expires.

### Requirements

- PHP >= 8.5, Symfony 7.4, dmstr/api-configuration-bundle 0.9, dmstr/openapi-json-schema-bundle 0.6, Doctrine ORM 3, league/flysystem 3.

## [0.1.0] - 2026-11-25

Initial public release.

### Added

- The connection type `filesystem` of dmstr/api-configuration-bundle (`endpoint_type: file`, adapter `local`): schema branch `filesystem.schema.json`, health probe and a thin API client.
- The allow-list of local roots (`dmstr_document_source.local_roots`, default env `DOCUMENT_SOURCE_LOCAL_ROOTS`), compared by real path.
- The idempotent seed command `document-source:connection:seed`.
- `SourceFilesystemFactoryInterface`, which builds a read-only Flysystem operator per connection.
- `FileSelector`, `SelectionCriteria` and `Selection`: file selection by root and include/exclude globs with symlink, file type and size guards.
- The import port `ImportSinkInterface` with `SourceItem` and `ItemOutcome`.
- PHPUnit suites `unit` and `integration` (test kernel, PostgreSQL) and a GitHub Action.

### Changed

- The endpoint identifier of a `filesystem` connection without a usable root is `urn:dmstr:filesystem`. Applications that matched the previous identifier of the in-application version of this bundle must update the match; the value is only reported in health results and never stored.

### Requirements

- Licence: MIT.
- PHP >= 8.5, Symfony 7.4, dmstr/api-configuration-bundle 0.7, dmstr/openapi-json-schema-bundle 0.5, Doctrine ORM 3, league/flysystem 3.

[Unreleased]: https://github.com/dmstr/document-source-bundle/compare/0.2.1...HEAD
[0.2.1]: https://github.com/dmstr/document-source-bundle/compare/0.2.0...0.2.1
[0.2.0]: https://github.com/dmstr/document-source-bundle/releases/tag/0.2.0
[0.1.0]: https://github.com/dmstr/document-source-bundle/releases/tag/0.1.0
