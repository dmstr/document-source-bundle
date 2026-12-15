<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:30:52 UTC -->

# Documentation

[Package README](../README.md)

| File | Content |
|---|---|
| [configuration.md](configuration.md) | Configuration tree, the allow-list of local roots, the env variable, the prepended migrations path |
| [connection-type.md](connection-type.md) | The `filesystem` connection type: schema branch, health probe, API client |
| [console-commands.md](console-commands.md) | The seed command `document-source:connection:seed` |
| [selection.md](selection.md) | Source filesystems per connection, file selection by root and globs, reading files |
| [import-port.md](import-port.md) | `ImportSinkInterface`, `SourceItem`, `ItemOutcome` and a sync run in outline |
| [security.md](security.md) | Allow-list, symlink, file type and size guards, residual risks |
| [upgrading.md](upgrading.md) | Upgrade steps for breaking releases |
| [development.md](development.md) | Running the tests, CI |

Where to start: [configuration.md](configuration.md), because without an allowed root a `local` connection reads nothing.
