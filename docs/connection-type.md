<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:30:52 UTC -->

# The `filesystem` connection type

[Documentation index](README.md) · [Package README](../README.md)

`Connection\FilesystemConnectionType` serves three registries of [dmstr/api-configuration-bundle](https://github.com/dmstr/api-configuration-bundle) and [dmstr/openapi-json-schema-bundle](https://github.com/dmstr/openapi-json-schema-bundle). The bundle tags it explicitly in `config/services.yaml`:

| Tag | Role |
|---|---|
| `dmstr_openapi_json_schema.provider` | contributes the `filesystem` branch to the unified `ApiConfiguration.configJson` schema |
| `dmstr_api_configuration.extension` | registers the type `filesystem` with `endpoint_type: file` and creates its API client |
| `dmstr_api_configuration.health_probe` | is the health probe of the type |

The only storage adapter of this version is `local`.

## Connection schema

The `filesystem` branch is [`src/Connection/filesystem.schema.json`](../src/Connection/filesystem.schema.json) (draft-07, no additional properties):

| Field | Type | Required | Meaning |
|---|---|---|---|
| `filesystem` | `true` | yes | discriminator flag (read-only) |
| `type` | `"filesystem"` | yes | connection type (read-only) |
| `endpoint_type` | `"file"` | yes | endpoint type (read-only); the registry knows only `rest` and `file` |
| `adapter` | `"local"` | yes, default `local` | storage adapter |
| `root` | string, 1-1024 characters | yes | root directory of the source; for `local` an absolute path within the allow-list, no `..` segments, no backslashes |

```json
{"filesystem": true, "type": "filesystem", "endpoint_type": "file", "adapter": "local", "root": "/mnt/documents/handbook"}
```

The `local` branch carries no secret. A branch that carries credentials marks them `writeOnly`, so dmstr/api-configuration-bundle encrypts them at rest and returns them masked (`ConfigSecrets::mask`). The schema does not check the allow-list, because the root may be mounted after the connection is created.

## Health probe

The health operation of dmstr/api-configuration-bundle, `GET /api_configurations/{id}/health` below the application's API prefix, and its command `app:api-configuration:health` call the probe with the decrypted configuration. For a `local` connection the probe checks, without listing the directory:

1. the root is set and absolute, and the adapter is `local`;
2. the root exists;
3. its real path lies within the allow-list;
4. it is a directory;
5. the application can open it (opened once, never listed, let alone recursively).

The probe never throws. A failure has `status: error` and one of these codes:

| Code | Cause |
|---|---|
| `CONFIGURATION` | no root, a relative root or an unsupported adapter |
| `NOT_FOUND` | the root is missing or not a directory |
| `NOT_ALLOWED` | the root lies outside the allow-list, also through a symlink |
| `NOT_READABLE` | the application cannot open the directory |

On success the result has `status: ok`, `authenticated: true` and the metadata `apiName: filesystem` and `custom: {adapter, root, realRoot}`.

The endpoint of a connection, as reported in the health result, is a `file://` URI of the root (RFC 3986, segments percent-encoded), or `urn:dmstr:filesystem` when the configuration has no usable root.

## API client

`createClient()` returns a `FilesystemConnectionClient`, a thin `ApiClientInterface` that exists because `ApiExtensionInterface::createClient()` requires one. `authenticate()` runs the probe and throws `AuthenticationFailedException` when it fails, `getHealthInfo()` returns the probe result, `getProjects()` and `getTodos()` return empty lists and `getTodo()` returns null. `app:api:test-connection` refuses connections whose endpoint type is not `rest`, so it does not test `filesystem` connections (endpoint type `file`); use `app:api-configuration:health` instead. Files are read through the source filesystem, see [selection.md](selection.md).

See also: [console-commands.md](console-commands.md), [configuration.md](configuration.md)
