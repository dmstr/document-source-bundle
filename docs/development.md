<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:30:52 UTC -->

# Development

[Documentation index](README.md) · [Package README](../README.md)

PHPUnit (configuration `phpunit.dist.xml`) has two test suites:

```bash
composer install
vendor/bin/phpunit --testsuite unit
vendor/bin/phpunit --testsuite integration
```

| Suite | Directory | Needs |
|---|---|---|
| `unit` | `tests/Unit` | no kernel, no database |
| `integration` | `tests/Integration` | the test kernel `tests/Kernel/TestKernel.php`; the group `database` also needs PostgreSQL |

- The unit tests cover schema, secret masking, health probe, allow-list, factory, selection criteria, selection and reading, the import port value objects and the seed configuration. Filesystem tests work on temporary trees under `sys_get_temp_dir()` (`tests/Support/TempTree.php`); `tests/Support/TestConfigSecrets.php` is a real `ConfigSecrets` with an insecure test key.
- The test kernel boots dmstr/api-configuration-bundle with what it needs and uses the system temp directory as allow-list. Tests in the group `database` connect to `DATABASE_URL` (default in `phpunit.dist.xml`, an existing environment variable wins) and create the schema by running the migrations. Without a server, run `vendor/bin/phpunit --testsuite integration --exclude-group database`.
- The test of an unreadable root is skipped when the tests run as root, because root ignores directory permissions.

CI is the GitHub Action `.github/workflows/tests.yml`: PHP 8.5 with `pdo_pgsql` and `sodium`, a PostgreSQL 18 service container, `composer validate --strict` and both suites, for pushes to `main`, `master` and `feature/**` and for pull requests.

See also: [Documentation index](README.md)
