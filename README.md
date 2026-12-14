<!-- file generated with AI assistance: Claude Code - 2026-11-25 17:00:37 UTC -->

# dmstr/document-source-bundle

[![Packagist](https://img.shields.io/packagist/v/dmstr/document-source-bundle)](https://packagist.org/packages/dmstr/document-source-bundle) [![Tests](https://github.com/dmstr/document-source-bundle/actions/workflows/tests.yml/badge.svg)](https://github.com/dmstr/document-source-bundle/actions/workflows/tests.yml) [![License](https://img.shields.io/packagist/l/dmstr/document-source-bundle)](LICENSE)

Symfony bundle for external document sources: file collections that an application imports again and again, such as a mounted directory of PDFs. It registers the connection type `filesystem` with [dmstr/api-configuration-bundle](https://github.com/dmstr/api-configuration-bundle) and provides the transport side of a sync: which files, read safely. What happens to each file (create, replace, skip, remove) stays in the application behind an import port.

## Installation

Requirements: PHP >= 8.5, Symfony 7.4, Doctrine ORM 3 with DoctrineMigrationsBundle, league/flysystem 3, [dmstr/api-configuration-bundle](https://github.com/dmstr/api-configuration-bundle) ^0.9 and [dmstr/openapi-json-schema-bundle](https://github.com/dmstr/openapi-json-schema-bundle) ^0.6, with what they require (API Platform 4, [dmstr/api-platform-utils-bundle](https://github.com/dmstr/api-platform-utils-bundle)).

```bash
composer require dmstr/document-source-bundle
```

Symfony Flex registers the bundle. Without Flex, add it to `config/bundles.php` after the bundles it builds on:

```php
Doctrine\Bundle\DoctrineBundle\DoctrineBundle::class => ['all' => true],
Doctrine\Bundle\MigrationsBundle\DoctrineMigrationsBundle::class => ['all' => true],
Symfony\Bundle\SecurityBundle\SecurityBundle::class => ['all' => true],
ApiPlatform\Symfony\Bundle\ApiPlatformBundle::class => ['all' => true],
Dmstr\ApiPlatformUtils\ApiPlatformUtilsBundle::class => ['all' => true],
Dmstr\OpenApiJsonSchema\OpenApiJsonSchemaBundle::class => ['all' => true],
Dmstr\ApiConfiguration\ApiConfigurationBundle::class => ['all' => true],
Dmstr\DocumentSource\DocumentSourceBundle::class => ['all' => true],
```

The bundle ships no migration of its own; the connections table comes from dmstr/api-configuration-bundle.

## Configuration

`local` connections read only below an allow-list of directories. By default it comes from an env variable:

| Variable | Default | Meaning |
|---|---|---|
| `DOCUMENT_SOURCE_LOCAL_ROOTS` | empty | comma-separated absolute directories, e.g. `/mnt/documents,/mnt/handbooks` |

An unset or empty variable allows nothing. Instead of the variable, the application can configure the list; a comma-separated string works as well:

```yaml
# config/packages/dmstr_document_source.yaml
dmstr_document_source:
    local_roots: ['/mnt/documents']
```

All checks compare real paths, so neither `..` nor a symlink leads out of an allowed directory. Mount the directories read-only. The bundle declares no permissions; access to the connections is governed by dmstr/api-configuration-bundle. Details: [docs/configuration.md](docs/configuration.md).

## Usage

1. Allow the directory (`DOCUMENT_SOURCE_LOCAL_ROOTS=/mnt/documents`), create the connection and check it:

   ```bash
   bin/console document-source:connection:seed handbook --root=/mnt/documents/handbook
   bin/console app:api-configuration:health <connection id>
   ```

2. Implement `Dmstr\DocumentSource\Import\ImportSinkInterface` and alias the interface to your service.

3. Run a sync: select, read, import, then remove what vanished.

   ```php
   $selection = $selector->select($factory->create($decryptedConfig), new SelectionCriteria('', ['**/*.pdf']));
   $seen = [];
   $clean = true;
   foreach ($selection as $file) {
       $seen[] = $file->sourceKey;
       $read = $selection->read($file, $maxBytes);
       $outcome = $read->isOk() ? $sink->import($scope, $read->item) : null;
       $clean = $clean && null !== $outcome && !$outcome->isFailed();
   }
   $sink->deleteVanished($scope, $seen, $clean && $selection->isComplete());
   ```

| Entry point | Purpose |
|---|---|
| `document-source:connection:seed` | create or update a `filesystem` connection idempotently |
| `GET /api_configurations/{id}/health`, `app:api-configuration:health` | health probe of a connection (operation and command of dmstr/api-configuration-bundle) |
| `Filesystem\SourceFilesystemFactoryInterface` | read-only Flysystem operator per connection |
| `Selection\FileSelector` | selection by root and include/exclude globs |
| `Import\ImportSinkInterface` | import port, implemented by the application |

## Features

- Connection type `filesystem` (`endpoint_type: file`, adapter `local`) with its schema branch ([docs/connection-type.md](docs/connection-type.md))
- Health probe that checks a root without listing it and never throws ([docs/connection-type.md](docs/connection-type.md))
- Idempotent seed command for setup scripts ([docs/console-commands.md](docs/console-commands.md))
- Allow-list of local roots, compared by real path, fail closed ([docs/configuration.md](docs/configuration.md))
- Read-only Flysystem operator per connection, never autowired as the application's own storage ([docs/selection.md](docs/selection.md))
- File selection by root and `**` globs; an unmounted source fails instead of looking empty ([docs/selection.md](docs/selection.md))
- Guarded reading: symlink, file type and size checks, device and inode comparison ([docs/security.md](docs/security.md))
- Import port with item outcomes and scoped removal of vanished documents ([docs/import-port.md](docs/import-port.md))

## Documentation

Detailed documentation: [docs/README.md](docs/README.md). Changes per release: [CHANGELOG.md](CHANGELOG.md).

## License

MIT, see [LICENSE](LICENSE).
