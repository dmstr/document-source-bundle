<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:30:52 UTC -->

# Upgrading

[Documentation index](README.md) · [Package README](../README.md)

Steps for the releases that need action. All other changes are listed in the [CHANGELOG](../CHANGELOG.md).

## 0.2.0 to 0.2.1

0.2.1 requires [dmstr/openapi-json-schema-bundle](https://github.com/dmstr/openapi-json-schema-bundle) `^0.7.0`; `^0.6` is no longer allowed. The code of this bundle is unchanged: it does not call the dependency's `InputSchemaValidator`, whose exception classes changed in 0.7.0.

1. Raise openapi-json-schema-bundle to 0.7 together with this bundle. It installs next to dmstr/api-configuration-bundle only from the release of that bundle that allows 0.7 as well, so raise api-configuration-bundle too if Composer reports a conflict.

## 0.1.x to 0.2.0

0.2.0 requires [dmstr/api-configuration-bundle](https://github.com/dmstr/api-configuration-bundle) `^0.9` and [dmstr/openapi-json-schema-bundle](https://github.com/dmstr/openapi-json-schema-bundle) `^0.6`. The code of this bundle is unchanged.

1. Raise both packages together with this bundle. Applications that stay on api-configuration-bundle 0.7 or openapi-json-schema-bundle 0.5 stay on 0.1.0.
2. Run `bin/console cache:pool:clear cache.app` after the deployment. A warm `cache.app` keeps serving the unified connection schema built by openapi-json-schema-bundle 0.5 until its `cache_ttl` expires.

See also: [development.md](development.md)
