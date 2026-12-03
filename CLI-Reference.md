# CLI Reference

`codebase-snapshot` is the canonical command; `snapshot` is an alias. Every command accepts
`--cwd`, `--format text|json` and most accept `--no-update-check`.

## Commands

| Command | Purpose |
| :--- | :--- |
| `setup` | Config, scripts, dependency, install and generate in one command. |
| `init` | Write a starter config; `--yes`, `--force`, `--dry-run`. |
| `generate` (default) | Build the snapshot. |
| `validate` / `check` | Re-hash the tree and report drift. |
| `health` | Audit the written snapshot; `--deep`, `--strict`, `--all-members`, `--no-config`, `--format json`. |
| `report` | Print layer metrics and the secret audit for a repository. |
| `impact` | Changed files, symbol-pruned callers, routes and candidate tests from the live index. |
| `guard` | What the change left untouched; `--hook <client>` reads one host payload. |
| `brief` | One redacted review pack for a question, a diff or changed paths. |
| `explain <path>` | Show layer, kind, part, include/exclude reason for one path. |
| `diff <a> <b>` | Compare two snapshots or manifest files. |
| `describe` | Print the machine-readable contract; `--format json`. |
| `update` | Bypass the cache and ask the registry; exit 0 current, 1 newer, 2 unreachable. |
| `skill` | Print the bundled agent skill; `--install` writes both registries. |
| `mcp` | Serve the repository over stdio, or HTTP with `--http`. |
| `serve` | Browser page + API + MCP on one local port. |

## Generate options

| Option | Default | What it does |
| :--- | :--- | :--- |
| `--out-dir <path>` | `snapshot` | Output directory. |
| `--max-part-bytes <n>` | 300 KB | Hard byte ceiling per part. Units: `120k`, `1.5mb`. |
| `--max-part-tokens <n>` | bytes/4 | Token ceiling; narrows the byte budget. |
| `--large-file-bytes <n>` | part budget | Preview threshold for a single file. |
| `--max-parts <n>` | off | Grow the part budget until at most n parts fit. |
| `--include <globs>` | none | Allow-list; a file must match one. |
| `--ignore <globs>` | none | Additional excludes for one run. |
| `--include-sensitive-files` | off | Emit `.env`, keys and other sensitive files. |
| `--discovery auto|git|walk` | auto | How candidates are found. |
| `--staged` | off | Only staged paths. |
| `--changed-since <ref>` | off | Only changed paths since a git ref. |
| `--with-dependents` | off | With `--staged`/`--changed-since`, include importers. |
| `--slice <question>` | off | Retrieval-planned subset. |
| `--slice-tokens <n>` | 30000 | Slice budget. |
| `--budget-tokens <n>` | off | Fit the whole snapshot into a token budget. |
| `--delta <path>` | off | Only what changed since a base snapshot. |
| `--pack single|xml|json` | off | Also write one full-repository file. |
| `--include-diffs` | off | Write `reports/diff.md`. |
| `--include-logs <n>` | off | Write `reports/log.md` with the last n commits. |
| `--token-tree` | off | Write `reports/tokens.md`. |
| `--skeleton` | off | Signatures instead of bodies for TS/JS. |
| `--strip-comments` | off | Remove comment text; line numbers stay. |
| `--sign` | off | Ed25519-sign the manifest. |
| `--sarif` | off | Write `reports/audit.sarif`. |
| `--include-monolith` | off | `full-codebase.json` and `.md`. |
| `--skip-artifacts <names>` | none | Omit named artifacts. |
| `--only-artifacts <names>` | none | Write only named artifacts. |
| `--remote <url>` | off | Shallow clone a remote repository. |
| `--ref <branch>` | default branch | Ref for `--remote`. |
| `--allow-private` | off | Allow private addresses and `file:` URLs. |
| `--attachment-slots <n>` | 10 | Destination file limit; 0 means no limit. |
| `--brief <path>` | none | Owner-written half of PROMPT.md. |
| `--prompt-task audit|review|explain` | audit | Which brief to write. |
| `--workspace <a,b>` | off | One snapshot per member plus `WORKSPACE.json`. |
| `--dry-run` | off | Compute but write nothing. |
| `--watch` | off | Regenerate when the tree changes. |
| `--no-config` | off | Ignore every config file. |

`--help` prints the full table with the same defaults; `describe --format json` is the
machine-readable contract and a test compares its defaults with a real dry run.

## Change analysis

`impact`, `guard` and `brief` share `--diff`, `--paths`, `--depth`, `--max-results`,
`--no-live` and `--no-cache`. They work without a prior `generate`: the live index reuses a
current manifest, overlays uncommitted edits, or scans the tree.

`impact` adds `--tests-paths`, `--run`, `--precise`, `--include-imports` and
`--include-cycles`. `guard` adds `--hook`, `--changed` and `--max-chars`. `brief` adds
`--max-tokens`, `--lines-per-file`, `--include-tests`, `--copy` and `--out`.

See [Change Guard](Change-Guard) and the site's impact and brief guides.

## Exit codes

| Code | Meaning |
| :--- | :--- |
| `0` | Success, or `update` reports current. |
| `1` | Validation drift, a failed audit, `update` reports newer, or an operation refused. |
| `2` | Usage error, no-TTY first run, or `update` cannot reach the registry. |

`--format json` keeps stdout pure JSON in success and error cases. Progress goes to stderr.
In text mode the human answer is normally on stderr too; `brief` writes its Markdown to stdout,
and `impact` writes to stdout for `--tests-paths` and `--format markdown`.

## MCP and serve options

    --http                 Streamable HTTP instead of stdio
    --port <n>             Bind port (0 picks a free one; 4789 mcp, 4788 serve)
    --host <addr>          Bind address (default 127.0.0.1)
    --token <value>        Bearer token (generated per run by default)
    --no-auth              Allow unauthenticated; refused on a non-loopback bind
    --allow-origin <list>  Extra CORS origins; loopback is always allowed

`serve` adds `--allow-private` for `file:` and private remote sources.
