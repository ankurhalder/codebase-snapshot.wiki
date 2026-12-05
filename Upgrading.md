# Upgrading

This wiki is for **0.22.3**. The CLI surface is additive, but 0.21 was a breaking MCP release: the
27 overlapping tools became seven, and reads are live by default. 0.22 added `guard` and the
portable plugin; 0.22.3 hardens the automatic surfaces. The full guide is
[docs/migration.md](https://github.com/ankurhalder/codebase-snapshot/blob/main/docs/migration.md).

## Fast path

    npx codebase-snapshot@0.22.3 --version
    npx codebase-snapshot@0.22.3 generate
    npx codebase-snapshot@0.22.3 validate
    npx codebase-snapshot@0.22.3 health --deep

If the old snapshot validates and health passes, you are current. If validation reports a
config/selection mismatch, regenerate with the same flags you now use.

## What changed in 0.22

| Area | Change |
| :--- | :--- |
| Change Guard | New `guard` command and `--hook` mode; the portable Agent Plugins package runs it after edits. |
| Health | `health` accepts `--no-config`; deep fidelity reports `skip` when nothing was replayed; packs and diffs are scanned under their source paths. |
| Redaction | Dockerfile fallback and `ENV \` values, YAML comments/block scalars/lists and JSON arrays are masked; diff hunks are redacted against both sides. |
| Live reads | MCP part reads verify their digest and fall back to the working tree; context windows are numbered and state truncation. |
| Explain and impact | Directories are described truthfully; type-only barrels and cross-language tests are followed; deleted files stay in the change set. |

## What changed since 0.12.14

| Area | Change |
| :--- | :--- |
| Commands | `health`, `serve`, `mcp --http`, `update` |
| Generate | `--remote`, `--include-diffs`, `--include-logs`, `--token-tree`, `--delta`, `--slice`, `--pack`, `--sign`, `--budget-tokens` |
| Config | artifact toggles, `logCount`, `pack`, `discovery`, `maxParts` |
| MCP | 27 -> 7 tools; snapshot optional, live reads by default; both protocol eras, modern HTTP headers and cache hints |
| Audit | body/count/pack replay, marker-aware redaction, per-section scanning, deep replay |
| Security | symlink/confined reads, ownership marker, redaction continuations, rate limits, part caps |

## Behaviour changes to know

1. **The MCP tool list changed.** `snapshot_impact`, `snapshot_context`, `snapshot_locate`,
   `snapshot_read`, `snapshot_validate`, `snapshot_explain` and `snapshot_generate` replace the
   old 27. A client pinned to a removed tool must be updated; this is why the release is 0.21.
2. **Reads are live by default.** A current snapshot is reused, uncommitted edits are overlaid
   in memory, and no snapshot is required. `snapshot_generate` is the only writer.
3. **`impact` and `brief` no longer require a prior generate.** They use the same live index and
   report their source and freshness.
4. `validate` accepts `--include-diffs`, `--include-logs` and `--token-tree` because those
   flags change the recorded artifact selection.
5. 0.22.3 is a one-off patch release approved after the audit fixes; pin `0.22.3` when the
   same version must run everywhere.
6. HTTP/MCP limits are strict: an empty batch is `-32600`, a body over the cap gets 413,
   content tools refuse a part over 16 MiB, and a clone in flight is cleaned on shutdown.
7. Modern (`2026-07-28`) HTTP requests need `MCP-Protocol-Version`, `Mcp-Method` and, for
   named calls, `Mcp-Name`. A missing or mismatched header is HTTP 400 with `-32020`; modern
   requests are stateless and cacheable results carry `ttlMs`/`cacheScope`.

## If you are on 0.12.x

Upgrade to the latest 0.12.x first, then to 0.22.3. The config format has not changed. Run
`health` after the first generate: it is the quickest way to find a snapshot that the newer
checks reject. Update the MCP client to the seven-tool names in the same step.

## If you are on 0.17.x-0.19.x

Regenerate once. The 0.18-0.20 line added security and audit checks; a snapshot that passes
validation can still fail health if it was hand-edited or produced before section-aware
scanning. Regenerating is cheaper than debugging a stale artifact.

## If you are on 0.20.x

Upgrade directly to 0.22.3, regenerate once, and replace your MCP tool names. The snapshot format
and config keys are compatible; the MCP surface and the live-read default are the breaking
changes. `impact` and `brief` can now run without a snapshot, so the first command after upgrade
can be `codebase-snapshot impact`.
