# Configuration

Configuration is data. A `.json` config is read by every surface; an executable `.ts`, `.js`,
`.mjs` or `.cjs` config is run by the CLI only. The MCP server and `serve` refuse executable
configs and say so, because a repository's config is not a decision about the host.

## Discovery order

The first existing file wins:

1. `snapshot.config.ts`
2. `snapshot.config.js`
3. `snapshot.config.mjs`
4. `snapshot.config.cjs`
5. `snapshot.config.json`
6. `.snapshotrc.json`
7. `.snapshotrc`
8. `package.json` -> `"snapshot"`

CLI flags override the file. `--no-config` ignores all of them. Unknown keys and unparseable
files are hard errors, not silent fallbacks.

`init --yes` writes `snapshot.config.json` by default. `--force` rewrites the file that already
exists; a JSON-family file keeps JSON, an ES-module `.ts`/ESM `.js`/`.mjs` keeps its format,
and a CommonJS `.js` or `.cjs` is refused rather than shadowed.

## Common settings

| Key | Type | Default | Notes |
| :--- | :--- | :--- | :--- |
| `preset` | string | detected | One of 25 presets, or `generic`. |
| `outDir` | string | `snapshot` | Replaced only if this tool wrote it. |
| `tmpDir` | string | `snapshot.tmp` | Staging root; locked per run. |
| `maxPartBytes` | number/string | `300k` | Hard per-part byte ceiling. |
| `maxPartTokens` | number | bytes/4 | Token ceiling; narrows the byte budget. |
| `largeFileBytes` | number/string | part budget | Preview threshold; never above the part budget. |
| `maxParts` | number/null | null | Experimental: grow the budget until the count fits. |
| `include` | string[] | [] | Allow-list globs. |
| `excludePatterns` | string[] | [] | Excludes; `--ignore` adds to them for one run. |
| `includeSensitiveFiles` | boolean | false | Emit `.env`, keys, `.npmrc`, ... |
| `attachmentSlots` | number | 10 | Destination file limit; 0 = no limit. |
| `discovery` | string | auto | `auto`, `git` or `walk`. |
| `layers`, `kinds` | rules | detected | Classification overrides. |
| `artifacts` | object | see below | Which reports/artifacts to write. |
| `brief` | path | unset | Owner-written half of PROMPT.md. |
| `promptTask` | string | audit | `audit`, `review` or `explain`. |
| `hooks` | object | {} | `afterGenerate(manifest)`; CLI only. |

Budgets accept units such as `120k`, `1.5mb`, or a plain number of bytes. `maxPartTokens`
cannot go below the byte floor; a value that would silently clamp is an error.

## Artifacts

On by default: `readme`, `prompt`, `manifest`, `parts`, `navigation`, `projectTree`, `audit`.
Off by default: `diff`, `log`, `tokenTree`, `monolith`.

    {
      "artifacts": {
        "diff": false,
        "log": false,
        "tokenTree": false
      }
      "includeMonolith": false
    }

`--skip-artifacts` omits names; `--only-artifacts` writes only the named set. Both are
recorded in the config digest, so `validate` must be passed the same flags.

## Excluding dependencies and generated trees

Presets already ignore ecosystem output (`node_modules`, `dist`, `target`, `__pycache__`, ...).
Add repository-specific exclusions when a generated directory is checked in:

    {
      "excludePatterns": ["generated/**", "vendor/**", "coverage/**"]
    }

Gitignore is honoured by both discovery modes. `walk` reads nested `.gitignore` files, so a
checkout without a usable `.git` directory can still produce the same selection.

## Hooks

    // snapshot.config.mjs - CLI only
    export default {
      hooks: {
        afterGenerate(manifest) {
          // runs after the snapshot is swapped into place
        }
      }
    };

The hook runs in the process working directory, not necessarily `--cwd`; resolve a relative
path against `manifest` or pass an absolute path. A throwing hook is a warning recorded in
the manifest, not a failed snapshot. MCP and `serve` strip hooks or refuse executable configs.

## Secrets

32 built-in rules cover common credentials, PEM blocks, Dockerfile `ENV`/`ARG`, quoted and
unquoted assignments, concatenated literals and multi-line values. `customPatterns` adds up to
64 bounded regular expressions; an unsafe expression is refused.

    {
      "secrets": {
        "customPatterns": [
          { "name": "internal-token", "pattern": "INT_[A-Za-z0-9]{20,}" }
        ],
        "disableDefaultPatterns": false
      }
    }

Sensitive files are excluded by default; `includeSensitiveFiles: true` is refused by MCP and
the web page. See [Security and Redaction](Security-and-Redaction).
