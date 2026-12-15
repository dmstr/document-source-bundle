<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:30:52 UTC -->

# Import port

[Documentation index](README.md) · [Package README](../README.md)

The bundle lists, selects and reads files. What happens to them, creating, replacing, skipping and removing documents, stays in the application behind the port `Import\ImportSinkInterface`. The bundle has no implementation: the application implements the interface and aliases it to its service.

```php
interface ImportSinkInterface
{
    public function import(string $scope, SourceItem $item, ?callable $progress = null): ItemOutcome;
    public function deleteVanished(string $scope, array $seenKeys, bool $runClean): int;
}
```

- `$scope` is an opaque string the application chooses. Every document written for it is attributed to it, and `deleteVanished()` only touches documents of the same scope, so two scopes on the same connection never remove each other's documents.
- `import()` imports one item to completion. It returns a failed outcome for item-level problems and throws only when the run cannot continue. `$progress` is `callable(int $done, int $total): void` for progress within the item.
- `deleteVanished()` removes the documents of the scope whose source key is not in `$seenKeys` and returns their number. With `$runClean` false it removes nothing and returns 0. A run is clean when the listing was complete and no item failed.

## `SourceItem`

One file, ready for `import()`, built by `Selection::read()`:

| Member | Meaning |
|---|---|
| `sourceKey` | path relative to the selection root, forward slashes, no empty, `.` or `..` segments |
| `filename` | base name, e.g. `report.pdf` |
| `metadata` | `array<string, mixed>`, empty from `read()` |
| `citationUrl` | URL the application links to for the item, or null |
| `lastModified` | Unix timestamp from the listing, or null |
| `stream()` | the content stream, rewound |
| `contents()` | all bytes, exactly as read |
| `size()` | size in bytes |
| `withMetadata()`, `withCitationUrl()` | copies that share the stream |
| `fromString($sourceKey, $bytes, ...)` | an item from bytes in memory, for tests and generated content |
| `isValidSourceKey($key)` | whether a key is well-formed |

The stream is `php://temp` and spills to disk above 2 MB. `stream()` and `contents()` both rewind, so the item can be read more than once; do not close the stream while the item is in use. A malformed source key throws `InvalidArgumentException`.

## `ItemOutcome`

| Factory | Status | Meaning |
|---|---|---|
| `created($documentId)` | `created` | a new document |
| `replaced($documentId)` | `replaced` | the document with the same source key was replaced |
| `skipped($documentId)` | `skipped` | content unchanged |
| `unpublished(?$reason)` | `unpublished` | the source marks the file as not published; it is not imported |
| `failed($reason, ?$documentId)` | `failed` | an item-level problem |

`isFailed()` is true for `failed`, and `STATUSES` lists all five status strings, for example as counter keys of a report.

## A sync run in outline

```php
$selection = $selector->select($factory->create($decryptedConfig), new SelectionCriteria('handbook', ['**/*.pdf']));
$seen = [];
$clean = true;
foreach ($selection as $file) {
    $seen[] = $file->sourceKey;          // a failed item still counts as seen
    $read = $selection->read($file, $maxBytes);
    $outcome = $read->isOk() ? $sink->import($scope, $read->item) : null;
    $clean = $clean && null !== $outcome && !$outcome->isFailed();
}
$deleted = $sink->deleteVanished($scope, $seen, $clean && $selection->isComplete());
```

Sync definitions, a sync job and remote adapters are not part of the bundle; an application builds them on top of the selection and this port.

See also: [selection.md](selection.md)
