# Budgets and Retrieval

A snapshot is designed to fit a context window, not to be as small as possible. Budgets are
enforced in bytes; token estimates are advisory.

## Byte budgets

`maxPartBytes` is a hard per-part ceiling. The partitioner fills a part until the next file
would exceed it, then starts another. A single file larger than the part budget becomes a
bounded preview with `truncationReason` and `omittedRanges`; it never silently loses bytes.

`largeFileBytes` sets the preview threshold and can be lower than `maxPartBytes`. `maxPartTokens`
is converted at four bytes per token and narrows the byte budget; the smaller ceiling wins.

    {
      "maxPartBytes": "292k",
      "maxPartTokens": 64000,
      "largeFileBytes": "200k"
    }

`--max-parts <n>` is the experimental inverse: it grows the part budget until the snapshot
has at most n parts. The chosen budget is recorded in `manifest.budgets.maxPartBytes`; a
warning says when it exceeds the configured ceiling.

## Token estimates

Two estimates exist, on purpose:

- `manifest.totals.estimatedTokens` uses `estimateTokens()`: word runs, punctuation and
  newline runs. It is the structural estimate the manifest reports.
- The byte-ratio planner (`--budget-tokens`, the token tree) uses one token per four bytes.

They differ by construction. Neither is a tokenizer count; every model tokenizes differently.
Use `--token-tree` to write `reports/tokens.md` with the byte-ratio per-file table.

## Context windows

`snapshot_context` is the MCP path from a question to a bounded reading set. It starts an
explicit symbol at its declaration span, honors explicit `ranges`, and only uses a question
span when at least two name tokens match; otherwise it keeps the old file-head behavior. Every
returned block carries real `fromLine`/`toLine` numbers and a receipt hash, and hidden
instructions are filtered before the budget is applied.

## Selecting less

    --include "src/**,docs/**"     # allow-list
    --ignore "**/*.test.ts"       # one-run excludes
    --staged                       # staged paths only
    --changed-since main           # changed paths plus untracked
    --with-dependents              # also include importers
    --delta previous/snapshot      # only what changed since a base snapshot

`--slice "question"` uses the retrieval planner to keep what answers a question;
`--slice-tokens` sets its budget. `--budget-tokens` selects whole files by value per token.
Both write `reports/selection.md` when the selection report is enabled.

## MCP retrieval

`snapshot_context` plans and reads a task-sized selection; `snapshot_locate` finds a path,
symbol, route or test without loading the part; `snapshot_read` returns a bounded window with
`nextFromLine`; `snapshot_impact` maps a change; `snapshot_explain` accounts for inclusion and
omission; `snapshot_validate` reports freshness. All of them use the live index and return a
trust envelope naming the source and any partial-coverage reason.

The search tools cap a scan at 4 MiB per part and report skipped oversized parts. Content
tools refuse a part above 16 MiB. If a snapshot is deliberately huge, narrow it with
`maxPartBytes` rather than asking a tool to load it whole.
