# Architecture

A generate run is a pipeline with one replaceable output directory at the end.

## 1. Discover

`auto` uses git when it can list the repository; otherwise it refuses rather than silently
walking. `git` requires a usable repository. `walk` reads the tree and nested `.gitignore`
files. Every candidate passes include/exclude rules, preset ignores, sensitive-name checks,
symlink checks and tool-owned-directory checks.

A symlink is followed only when its target is included under its own name and stays inside
the root. A nested `.codebase-snapshot` marker without a complete inventory is not treated as
tool output; it is recorded with a reason instead of hiding a subtree.

## 2. Derive

Each file body is redacted, then optionally stripped/skeletonized. Summaries are AST-based
when a language profile exists, structural otherwise. Files are classified into layers and
kinds by the preset and config rules.

## 3. Partition

Files are ordered by layer/kind/value and packed into parts under `maxPartBytes`. A file that
cannot fit becomes a head/tail preview with `truncationReason` and `omittedRanges`. The
partitioner never cuts a file mid-line and calls it complete.

## 4. Write

Parts, manifest, README, PROMPT, reports and optional artifacts are written into a per-run
staging directory under `tmpDir`. A worker thread refreshes the lock heartbeat while the
synchronous run blocks the main thread.

## 5. Swap

The previous `outDir` is moved aside, staging is renamed into place, and the old copy is
removed only after the new one is complete. A crash between the two renames is recovered on
the next run from the single `.backup-*` directory. A failed run preserves the previous
snapshot. The ownership marker is written last, so a half-written directory is never claimed.

## 6. Read

MCP reads are live by default: a current manifest is reused, uncommitted edits are overlaid in
memory, or a confined scan runs when no snapshot exists. `serve` reads only the snapshot. When a
part is read, `partPathFor` requires a regular file whose real path stays inside `parts/`.
Content tools cap a part at 16 MiB; search caps a scan at 4 MiB per part.

## Invariants

- Every candidate is in `files[]` or `skipped[]`.
- Every preview records why and where.
- No artifact contains an unmasked secret.
- A part never exceeds its recorded budget.
- A replaced directory was written by this tool and its inventory matches.
- The manifest's counts equal the data they summarise.

These are asserted by the generator's in-memory checks and by the test suite; `health`
re-derives them from the written files.
