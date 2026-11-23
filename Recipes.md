# Recipes

Concrete workflows for common jobs. Every command is the 0.20.13 form; replace the path and
budget with yours.

## Give a repository to Claude, ChatGPT or Cursor

    npx codebase-snapshot@0.20.13 init --yes
    npx codebase-snapshot@0.20.13 generate

Attach `snapshot/PROMPT.md` first, then the parts it lists. `PROMPT.md` explains what the
snapshot contains and omits, so the model does not assume the missing files are empty.

## Gate a pull request on a current snapshot

    npx -y codebase-snapshot@0.20.13 generate
    npx -y codebase-snapshot@0.20.13 validate
    npx -y codebase-snapshot@0.20.13 health --strict

Fail the job on exit `1` (drift/audit) or `2` (usage). `--format json` keeps stdout parseable
for a bot comment.

## Fit a 32k context window

    npx codebase-snapshot@0.20.13 generate --max-part-bytes 100k --max-parts 4
    npx codebase-snapshot@0.20.13 health

If the repository is larger than the window, use `--slice "how does auth work?"` or
`--budget-tokens 24000` instead of shrinking every part. Both write
`reports/selection.md` when the selection artifact is enabled.

## Review only what a PR changed

    npx codebase-snapshot@0.20.13 generate --changed-since origin/main --with-dependents

From MCP, `snapshot_diff_context` is the review-oriented tool; the CLI run above keeps the
changed files, their importers and their tests.

## Monorepo

    npx codebase-snapshot@0.20.13 generate --workspace packages/api,packages/web
    npx codebase-snapshot@0.20.13 health --all-members

Each package gets its own snapshot and the root gets `WORKSPACE.json`. See
[Workspaces](Workspaces).

## Serve it over MCP

    npx -y codebase-snapshot@0.20.13 mcp --cwd /abs/path/to/repo

For HTTP:

    npx -y codebase-snapshot@0.20.13 mcp --http --port 4789

Pass the printed bearer token. A client that supports resources can read
`snapshot://prompt` and `snapshot://manifest` directly.

## Pre-commit

    npx codebase-snapshot@0.20.13 init --install-hook

The hook refuses to replace a foreign `pre-commit`. It checks the snapshot is current before
the commit, so a stale artifact is harder to publish by accident.

## Share without leaking

    npx codebase-snapshot@0.20.13 generate
    npx codebase-snapshot@0.20.13 health --deep

Read `reports/audit.md` before sharing. Sensitive files are excluded by default; redaction
masks values. Do not add `--include-sensitive-files` for a snapshot that leaves your machine.

## CI cache

The snapshot is deterministic for the same tree, config and flags. Cache it by the recorded
commit + config digest, and regenerate on a miss. Do not cache a snapshot across a config
change; `validate` will report the mismatch.
