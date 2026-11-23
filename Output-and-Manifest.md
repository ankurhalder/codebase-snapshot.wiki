# Output and Manifest

A successful generate writes one directory. The default layout:

    snapshot/
      .codebase-snapshot       ownership proof written last
      README.md
      PROMPT.md
      manifest.json
      parts/
        part-001.md
        ...
      reports/
        project-tree.md
        navigation.md
        audit.md
        diff.md               optional
        log.md                optional
        tokens.md             optional
        audit.sarif           optional

The directory is replaceable only when this tool wrote it: the marker records the generator,
schema version, run id, state, manifest digest and a byte+SHA-256 inventory of every file.
A hand-written or mismatched marker is refused, and foreign files are preserved.

## Parts

Each part is Markdown with a header, a file list and one section per file:

    # Codebase Snapshot Part 001 of 009
    ...
    <a id="src-index-ts-..."></a>
    ### FILE: src/index.ts
    - Meta: src/util | typescript | full | 120 lines (4.2 KiB)
    #### Content
    ````typescript
    ...
    ````

Fences grow when the body contains backticks. A file that cannot fit its part is a bounded
preview; the manifest says `isPreviewTruncated`, `truncationReason`, and `omittedRanges`.

## Manifest

`manifest.json` is schema `3.0.0`. The fields an agent usually reads:

| Field | Meaning |
| :--- | :--- |
| `generator`, `schemaVersion` | Build and schema. |
| `git` | Branch, commit, dirty state, whether the branch came from git. |
| `budgets` | The per-part bytes actually enforced. |
| `config` | Resolved settings and their digest. |
| `counts` | Files, bytes, lines, parts, skips, previews, incomplete entries. |
| `totals` | Candidate/included/skipped counts and emitted content bytes. |
| `files[]` | Every included file: path, hash, part, layer, kind, inclusion mode, ranges. |
| `skipped[]` | Every excluded path with a reason (`gitignore`, `sensitive-file`, ...). |
| `incomplete[]` | Every preview and exactly which lines are missing. |
| `parts[]` | Part filenames, hashes, sizes, counts and included files. |
| `artifacts` | Hash and size of every written report. |
| `fingerprint` | Content fingerprint over the parts. |
| `warnings` | Non-fatal problems, including hook failures. |

`files[]` says what was written; `truncationReason`/`omittedRanges` say why and where bytes
were removed. A preview with no reason fails the run's own integrity check.

## Validate

    codebase-snapshot validate

`validate` checks the manifest shape, path confinement, config digest, file hashes, artifact
digests, `incomplete[]` consistency and, when present, the Ed25519 signature. Exit `0` current,
`1` drift or malformed. It does not rewrite anything.

## Skipped paths

A file can be skipped because it is ignored, sensitive, binary, absent, unreadable, outside
the root, or a tool-owned output. The reason and a short detail are recorded. Nothing
disappears silently; `verifyInMemory` asserts every candidate is in `files[]` or `skipped[]`.
