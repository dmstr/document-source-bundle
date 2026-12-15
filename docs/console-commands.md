<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:30:52 UTC -->

# Console commands

[Documentation index](README.md) · [Package README](../README.md)

## `document-source:connection:seed`

Creates a `filesystem` connection or brings it in line with the options, for setup scripts:

```bash
bin/console document-source:connection:seed documents --root=/mnt/documents
bin/console document-source:connection:seed handbook --root=/mnt/documents/handbook
```

| Argument or option | Required | Default | Meaning |
|---|---|---|---|
| `name` | yes | | connection name, the seed key among `filesystem` connections |
| `--root` | yes | | root directory; for `local` an absolute path within the allow-list |
| `--adapter` | no | `local` | storage adapter |

The connection is looked up by its name among the connections of type `filesystem`:

| Situation | Result | Output |
|---|---|---|
| no connection of that name | created, active | `created` |
| one with a different configuration | updated in place, its active flag kept | `updated` |
| one with the same configuration | left alone, no flush, `updatedAt` unchanged | `unchanged` |

The stored configuration is decrypted before the comparison, and key order does not count, so encrypted secrets of adapters that declare any do not make an unchanged definition look changed. The result words are also the constants `RESULT_CREATED`, `RESULT_UPDATED` and `RESULT_UNCHANGED` of `FilesystemConnectionSeedCommand`.

The connection is validated against the unified connection schema before anything is written, so the seed reports the same violations as the API. The command does not read the root and does not check the allow-list, because the root may be mounted later; check it with `app:api-configuration:health` from dmstr/api-configuration-bundle.

Exit codes:

| Code | When |
|---|---|
| `0` | created, updated or unchanged |
| `1` | the configuration is invalid (nothing is written), or two or more `filesystem` connections share the name |
| `2` | `--root` is missing or empty |

See also: [connection-type.md](connection-type.md), [configuration.md](configuration.md)
