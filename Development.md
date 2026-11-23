# Development

The repository is TypeScript, bundled with tsup to ESM + CJS + types, tested with
`node --test`. The only runtime dependency is `typescript`.

## Layout

| Path | Contains |
| :--- | :--- |
| `src/index.ts` | `generateSnapshot`, public surface, output guards |
| `src/cli.ts` | argument parsing, commands, exit codes |
| `src/config.ts` | config discovery, validation, `resolveConfig` |
| `src/scanner/` | file collection, git info, ignores |
| `src/ast/` | TypeScript parsing and language profiles |
| `src/presets/` | 25 presets and detection |
| `src/partitioner/` | budgeting and part rendering |
| `src/wizard/` | setup and config template |
| `src/agent/` | machine contract and bundled skill |
| `src/mcp/` | protocol, transport, tools, resources, prompts |
| `src/validator/` | drift detection |
| `tests/` | unit and integration suites |

## Build and test

    npm install
    npm run build
    npm run lint
    npm run typecheck
    npm test
    npm run verify

`npm test` uses `scripts/test-run.mjs`, which points TEMP/TMP/TMPDIR at one scratch root and
deletes it at the end. Create scratch trees with `makeTempDir(t, prefix)` from
`tests/helpers/temp.js` so cleanup is automatic.

`npm run verify` is the publish gate: lint, typecheck, tests, workflow pins, docs sync, site
build, link check, site audit, readme lint and tarball check. Do not run a build or pack-check
concurrently with tests; they share `dist/`.

## Rules

1. No silent fallbacks. Unknown flags, presets, config keys and unparseable files are errors.
2. Never destroy user data. Replacing `outDir` requires a valid complete ownership marker and
   an inventory match.
3. Never leak secrets. Mask only the matched span; do not emit an excerpt of a matched line.
4. Progress to stderr; `--format json` keeps stdout parseable.
5. The contract must not lie. Update `describe` and the docs with behaviour.
6. Every scanned path is in `files[]` or `skipped[]`.

## Releases

The current line is `0.20.x` with literal sub-bumps. Every change gets a version, a
`CHANGELOG.md` entry and a tag; never `1.0.0`. `sync-docs` keeps marked version surfaces
consistent, and `pack-check` fails if the lockfile disagrees.

    npm run verify
    npm pack --dry-run
    git tag v0.20.x
    git push origin main --tags

Publishing is a separate, authenticated step. The `publish-train` workflow can republish a
specific tag; routine releases use the normal publish workflow.
