<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:30:52 UTC -->

# Source filesystems and file selection

[Documentation index](README.md) · [Package README](../README.md)

## Source filesystems

`Filesystem\SourceFilesystemFactoryInterface::create(array $config): SourceFilesystem` takes the **decrypted** `configJson` of a connection (`ConfigSecrets::decrypt()` of dmstr/api-configuration-bundle) and returns its read side; keys starting with `_` are ignored. The service `SourceFilesystemFactory` is the only place source operators come from, and a test can alias the interface to a fake.

For `local` the factory resolves the root through the allow-list and serves it with a Flysystem `LocalFilesystemAdapter` with `SKIP_LINKS` and lazy root creation, so it never creates the root on a read-only mount. `SourceFilesystem` carries the `operator`, the `adapter` name and, for `local`, the real path of the root as `localRoot`.

| Exception | Cause |
|---|---|
| `InvalidSourceConfigurationException` | unknown adapter, no root, or the root is not a directory |
| `PathNotAllowedException` | the root is relative, missing or outside the allow-list |

The factory and its results are never registered as `League\Flysystem\FilesystemOperator`: in a host application that service type is usually its own document storage, and a source must never be autowired in its place.

## Selection criteria

`Selection\SelectionCriteria($root = '', $include = [], $exclude = [])` says which files of a connection to read:

- `root` is relative to the connection root, `''` is the connection root itself. It may not have a leading or trailing slash, empty, `.` or `..` segments, backslashes or NUL bytes.
- Globs follow symfony/finder's `Glob`: `*` and `?` stay within a path segment, `**` spans segments, `{a,b}` and `[abc]` work, dot files match like any other file. They match the path relative to the selection root, so `*.pdf` selects top-level files only and `**/*.pdf` selects them at every depth.
- No include glob selects every file; an exclude glob always wins.
- A glob may not be empty or contain `..`, a leading slash, a backslash or a NUL byte.

Malformed criteria throw `InvalidSelectionException` in the constructor.

## Opening a selection

`FileSelector::select(SourceFilesystem, SelectionCriteria): Selection` checks the selection root once, before anything is listed. A missing root, one that is not a directory, or one that leads out of the connection root through a symlink throws `SourceUnavailableException`, so an unmounted source never looks like an empty one.

## Iterating

Iterating a `Selection` lists the selection root recursively and yields a `SelectedFile` per matching regular file:

| Property | Meaning |
|---|---|
| `sourceKey` | path relative to the selection root, forward slashes, no leading slash |
| `path` | path relative to the connection root, as the operator expects it |
| `listedSize` | size from the listing in bytes, or null |
| `lastModified` | Unix timestamp from the listing, or null |

Directories are not yielded, and the adapter skips symlinks. A listing error throws `SourceUnavailableException`. `isComplete()` is true only after a full pass.

`rejected()` returns a `list<RejectedFile>` (`path`, `reason`) of the files the last pass did not yield because reading them is unsafe. They are no failure of the run and do not count as seen:

| Reason | Cause |
|---|---|
| `outside_root` | the real path leaves the selection root |
| `not_a_regular_file` | FIFO, socket or device |
| `unsupported_name` | the name is no usable source key, or its path collides with another listed path |

## Reading a file

`Selection::read(SelectedFile $file, int $maxBytes): ReadResult` reads one file and never throws for item-level problems; a negative limit throws `InvalidArgumentException`. The checks, in order:

1. for `local`: the real path still lies within the selection root, and it is a regular file;
2. the size from `fileSize()` is at most `$maxBytes`, before anything is read;
3. for `local`: the opened file is the checked one (device and inode);
4. at most `$maxBytes + 1` bytes are copied, so a file that grew after the size check is refused too.

The content passes through as bytes: binary files, NUL bytes and invalid UTF-8 are not interpreted. `ReadResult::isOk()` tells success from failure; on success `item` is a `SourceItem` (see [import-port.md](import-port.md)), on failure `failureCode` and the readable `failure` say why:

| `failureCode` | Cause |
|---|---|
| `vanished` | the file disappeared between listing and reading |
| `too_large` | the file exceeds `$maxBytes` |
| `unreadable` | not a regular file, or reading failed |
| `outside_root` | the file leads outside the selection root, or was replaced while it was opened |

A failed read still counts as seen, and the run is no longer clean. The size limit is not bundle configuration: the application passes its own.

See also: [import-port.md](import-port.md), [security.md](security.md)
