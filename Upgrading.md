# Upgrading

This wiki is for **0.20.13**. Nothing has been removed since 0.12.14; every command, flag,
config key and MCP tool still works. The full guide is
[docs/migration.md](https://github.com/ankurhalder/codebase-snapshot/blob/main/docs/migration.md).

## Fast path

    npx codebase-snapshot@0.20.13 --version
    npx codebase-snapshot@0.20.13 generate
    npx codebase-snapshot@0.20.13 validate
    npx codebase-snapshot@0.20.13 health --deep

If the old snapshot validates and health passes, you are current. If validation reports a
config/selection mismatch, regenerate with the same flags you now use.

## What changed since 0.12.14

| Area | Change |
| :--- | :--- |
| Commands | `health`, `serve`, `mcp --http`, `update` |
| Generate | `--remote`, `--include-diffs`, `--include-logs`, `--token-tree`, `--delta`, `--slice`, `--pack`, `--sign`, `--budget-tokens` |
| Config | artifact toggles, `logCount`, `pack`, `discovery`, `maxParts` |
| MCP | 8 -> 26 tools, 2 -> 7 prompts, report resources, both protocol eras, modern HTTP headers and cache hints |
| Audit | body/count/pack replay, marker-aware redaction, per-section scanning, deep replay |
| Security | symlink/confined reads, ownership marker, redaction continuations, rate limits, part caps |

## Behaviour changes to know

1. `validate` accepts `--include-diffs`, `--include-logs` and `--token-tree` because those
   flags change the recorded artifact selection.
2. The 0.20 line is published in place: `0.20.13`, `0.20.14`, ... may be on npm. Earlier
   lines published only at `x.y.0`. Pin an exact version when it matters.
3. HTTP/MCP limits are strict: an empty batch is `-32600`, a body over the cap gets 413,
   content tools refuse a part over 16 MiB, and a clone in flight is cleaned on shutdown.
4. Modern (`2026-07-28`) HTTP requests need `MCP-Protocol-Version`, `Mcp-Method` and, for
   named calls, `Mcp-Name`. A missing or mismatched header is HTTP 400 with `-32020`; modern
   requests are stateless and cacheable results carry `ttlMs`/`cacheScope`.

## If you are on 0.12.x

Upgrade to the latest 0.12.x first, then to 0.20.13. The config format has not changed. Run
`health` after the first generate: it is the quickest way to find a snapshot that the newer
checks reject.

## If you are on 0.17.x-0.19.x

Regenerate once. The 0.18-0.20 line added security and audit checks; a snapshot that passes
validation can still fail health if it was hand-edited or produced before section-aware
scanning. Regenerating is cheaper than debugging a stale artifact.
