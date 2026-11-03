# Output

What lands in `snapshot/`, and what each field means.

```
snapshot/
├── .codebase-snapshot            # ownership evidence (JSON) — do not edit
├── README.md                     # index of parts, layers and counts
├── manifest.json                 # the machine-readable index
├── parts/
│   └── part-001.md …             # the code, grouped by layer, size-capped
├── reports/
│   ├── project-tree.md           # directory tree with included/skipped marks
│   ├── navigation.md             # part → modules, and the import graph
│   └── audit.md                  # redactions, skips, large files, warnings
└── full-codebase.json / .md      # only with --include-monolith
```

## Parts

Every file is introduced by a header carrying its layer, kind, language, inclusion mode, source
bytes, source lines, included lines, SHA-256 and summary quality — followed by a fenced summary of
the structure that was extracted (imports, exports, functions, classes, components, routes…) and
then the body.

`largeFileBytes` decides what a body looks like:

| Inclusion | When | What you get |
| :--- | :--- | :--- |
| `full` | fits within the part budget | the whole redacted file |
| `preview` | larger than `largeFileBytes` (`isLarge: true`) | head + tail, with the omitted line count |
| `preview` | larger than the part budget (`isPreviewTruncated: true`) | as much as fits, stated in the header |

## `manifest.json`

| Field | Meaning |
| :--- | :--- |
| `schemaVersion` | format version, independent of the package version |
| `generator` | this tool and the version that produced the snapshot |
| `git` | branch, commit and whether the tree was dirty (`false` outside a repo, meaning "not known to be dirty") |
| `fingerprint` | digest of the included set; identical inputs give an identical fingerprint |
| `counts` / `totals` | files, lines, bytes, parts, skipped, previews |
| `config` | the effective settings, so `validate` can detect config drift |
| `files[]` | every included file: `relativePath`, `layer`, `kind`, `language`, `part`, `sizeBytes`, `lines`, `hashSha256`, `inclusionMode`, `isLarge`, `isPreviewTruncated`, and a `summary` when the language has one |
| `skipped[]` | every skipped file: `path`, `reason`, `detail` |
| `parts[]` | part filename, byte size, SHA-256, lines, files, layers covered |
| `indexes` | routes, components, handlers, features, central files, directives |
| `artifacts` | what was actually written: `fullJson` / `fullMarkdown` are `null` when absent |
| `validation` | the verdict from the integrity pass |
| `warnings` | everything that could not be done, including a throwing `afterGenerate` hook |

## Skip reasons

| Reason | Meaning |
| :--- | :--- |
| `excluded` | matched your `excludePatterns`, or missed a non-empty `include` |
| `default-ignore` | built-in ignore list or the preset's ecosystem ignores (`node_modules`, `dist`, `target`, `__pycache__`, …) |
| `gitignore` | ignored by `.gitignore`, in git and non-git scans alike |
| `sensitive-file` | credential-bearing name (`.env`, `*.pem`, `.npmrc`, `id_rsa`, …) |
| `sensitive-path` | the path itself matched a secret rule; the recorded path is masked |
| `binary` | binary content or extension |
| `symlink` / `outside-root` | a link inside the root is not followed; one pointing outside is refused |
| `not-file` / `read-error` | vanished, unreadable or not a regular file |

`explain` adds two reasons of its own: `missing` and `not-discovered`.

## The ownership marker

`.codebase-snapshot` is a JSON record — generator, version, schema version, creation time, a
random run id, `state`, a digest of the manifest and the inventory of every file written.
`generate` replaces a directory only when that record is complete and the directory holds nothing
outside the inventory. Anything else is refused, and the refusal names the entries that blocked it.

## Monolith

`--include-monolith` writes the entire snapshot as one file pair: `full-codebase.md` carries the
full redacted body of every included file (not the parts' previews), and `full-codebase.json`
carries the same content plus the embedded manifest. `--max-monolith-bytes` skips it when it would
be too large, records the warning and leaves `artifacts.fullJson: null` — the summary only names
files that were actually written.
