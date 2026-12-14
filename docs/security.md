<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:30:52 UTC -->

# Security

[Documentation index](README.md) · [Package README](../README.md)

- **Allow-list first.** A `local` connection reads nothing outside `dmstr_document_source.local_roots` (by default `DOCUMENT_SOURCE_LOCAL_ROOTS`), compared by real path. An empty list allows nothing, see [configuration.md](configuration.md).
- **Symlinks are not followed.** The adapter skips link entries (`SKIP_LINKS`), and every matching file is checked by real path against the selection root, at listing time and again right before it is read. A file replaced by a symlink between listing and reading is refused.
- **Only regular files.** FIFOs, sockets and devices are rejected, so a FIFO cannot block a run.
- **Colliding names.** The local adapter lists a backslash in a name as a slash, so such a name can collide with another path. The second listing of a path is rejected as `unsupported_name`, and a lone `a\b.md`, listed as `a/b.md`, cannot be read and fails with `vanished`.
- **Size limit before reading.** The size is checked before anything is read, and the copy stops one byte past the limit.
- **No credentials in messages.** Exception and failure messages name paths and reasons, never a credential of the connection.

## Residual risk

A race remains for an attacker with write access to the source directory, who swaps a path component between the checks and the open. The device and inode comparison after opening narrows it. Mount sources read-only and grant write access to trusted parties only.

See also: [selection.md](selection.md), [configuration.md](configuration.md)
