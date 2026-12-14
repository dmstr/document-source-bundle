<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:30:52 UTC -->

# Configuration

[Documentation index](README.md) · [Package README](../README.md)

## Configuration tree

The tree under `dmstr_document_source` has one key, and it is optional:

```yaml
# config/packages/dmstr_document_source.yaml
dmstr_document_source:
    # Directories below which `local` connections may read.
    # A list, or a comma-separated string.
    local_roots: '%env(csv:DOCUMENT_SOURCE_LOCAL_ROOTS)%'   # default
```

| Key | Type | Default |
|---|---|---|
| `local_roots` | list of absolute directories, or a comma-separated string | `'%env(csv:DOCUMENT_SOURCE_LOCAL_ROOTS)%'` |

The resolved value is the container parameter `dmstr_document_source.local_roots`, which feeds `Filesystem\LocalRootAllowList`.

## Environment variable

| Variable | Default | Meaning |
|---|---|---|
| `DOCUMENT_SOURCE_LOCAL_ROOTS` | empty | Comma-separated absolute directories, e.g. `/mnt/documents,/mnt/handbooks`. Read only while `local_roots` keeps its default. |

The bundle sets the parameter `env(DOCUMENT_SOURCE_LOCAL_ROOTS)` to an empty string, so an unset variable is no container error.

## The allow-list of local roots

`local` connections read only below the entries of `local_roots`:

- An empty list, an unset or an empty variable allows nothing: the bundle fails closed.
- Empty and relative entries are dropped, entries that do not exist never match.
- All checks compare real paths (`realpath()`). A connection root is allowed when its real path equals an entry's real path or lies below it. Neither `..` nor a symlink moves a root out of the allowed tree, and `/mnt/documents2` is not within `/mnt/documents`.
- The connection schema does not check the allow-list, because a root may be mounted after the connection is created. The source filesystem factory and the health probe check it.

Mount the directories read-only into the application and worker containers; [security.md](security.md) explains why.

## Prepended configuration

The bundle prepends its migrations path to `doctrine_migrations`:

```yaml
doctrine_migrations:
    migrations_paths:
        'Dmstr\DocumentSource\Migrations': '<bundle>/migrations'
```

DoctrineMigrationsBundle must therefore be registered. This version ships no migration of its own; the table of the connections, `dmstr_api_configuration`, comes from the migrations of [dmstr/api-configuration-bundle](https://github.com/dmstr/api-configuration-bundle).

## What is not configuration

- The size limit for reading a file is an argument of `Selection::read()`, so each application passes its own limit.
- The bundle declares no permissions and no secured operations. Access to the connections is governed by dmstr/api-configuration-bundle.

See also: [connection-type.md](connection-type.md), [security.md](security.md)
