# MCP Server

`codebase-snapshot mcp` serves the validated snapshot to a Model Context Protocol client.
Reads come from `parts/` and `manifest.json`, not from the working tree, so excluded files
cannot be read back and redaction still applies.

## Transports

stdio (default):

    npx -y codebase-snapshot@0.20.13 mcp --cwd /path/to/repo

Streamable HTTP:

    npx -y codebase-snapshot@0.20.13 mcp --http --port 4789

The HTTP transport prints a bearer token; pass it as `Authorization: Bearer ...`. Loopback is
the default; a non-loopback bind requires a token. `--no-auth` is refused off loopback.
Legacy `GET /sse` and `POST /messages` are supported for older clients.

The server speaks legacy (`2025-11-25`, `2025-06-18`) and modern (`2026-07-28`) protocol eras,
never responds to notifications, caps a stdio line at 32 MiB, and runs at most four tool calls
in flight (`-32001` overload).

### Modern HTTP rules

A modern request must carry `MCP-Protocol-Version`, `Mcp-Method` and — for `tools/call`,
`resources/read` and `prompts/get` — `Mcp-Name`. The server compares each header with the
parsed body and returns HTTP 400 with JSON-RPC `-32020` when one is missing or disagrees.
`Mcp-Name` may use the specification's Base64 sentinel, which is decoded before comparison.
The CORS preflight allows these headers.

Modern requests are stateless: an `mcp-session-id` is ignored, and one is never minted or
echoed. `server/discover`, `tools/list`, `prompts/list`, `resources/list`,
`resources/read` and `resources/templates/list` carry `ttlMs: 0` and
`cacheScope: "private"`; a regenerated snapshot must not come from a stale cache. A missing
modern resource is `-32602`; a legacy client keeps `-32002`.

The interoperability tests use the official MCP v2 client over modern stdio and modern HTTP.
The client is a development dependency only.

## Tools

The server exposes 26 tools. Only `snapshot_generate` writes; the other 25 are marked
`readOnlyHint`.

| Group | Tools |
| :--- | :--- |
| Orient | `snapshot_status`, `snapshot_health`, `snapshot_budget`, `snapshot_stats` |
| Discover | `snapshot_locate`, `snapshot_entrypoints`, `snapshot_routes`, `snapshot_neighbors`, `snapshot_cycles` |
| Read | `snapshot_read`, `snapshot_context`, `snapshot_symbol`, `snapshot_search`, `snapshot_query`, `snapshot_explain` |
| Plan | `snapshot_plan`, `snapshot_plan_for`, `snapshot_answer` |
| Change-aware | `snapshot_diff_context`, `snapshot_review`, `snapshot_dependents`, `snapshot_tests` |
| History/workspace | `snapshot_history`, `snapshot_workspace` |
| Validate/build | `snapshot_validate`, `snapshot_generate` |

All tools take `outDir`; most take `root`. An `outDir` argument must resolve inside the served
repository, and the project's configured `outDir`/`tmpDir` are confined to that root too.
Responses are bounded: file windows default to 200 lines, a single response is capped at
64 KiB, and content tools refuse a part above 16 MiB.

## Prompts

Seven prompts: `orient`, `keep-current`, `audit`, `review`, `explain`, `onboard`,
`security-review`. They are workflows, not magic; each names the tools it expects.

## Resources

Always listed: `snapshot://manifest`, `snapshot://contract`, `snapshot://skill`,
`snapshot://prompt`, and one `snapshot://parts/{index}` per part. Report resources are listed
only when the run wrote them. A resource read is all-or-nothing; above 512 KiB it fails with
`-32000` rather than returning a truncated document. A resource this build serves but the
snapshot does not contain is `-32602` for a modern client and `-32002` for a legacy one.

## Security

Loopback by default; constant-time token comparison; CORS only for loopback and explicit
`--allow-origin`. The HTTP body cap is 2 MiB; legacy batches are capped at 100 messages, a
modern request must be one message, the rate limit is 60 JSON-RPC messages per 10 s per
address, and legacy sessions expire after 30 minutes (at most 64 are stored). An empty batch
is invalid (`-32600`); a batched initialize must be alone. Modern routing headers are verified
against the body before dispatch, so an intermediary cannot route on one value while the
server executes another.

MCP refuses executable configs and `includeSensitiveFiles: true`. Custom secret regexes are
bounded, and a rejected regex is an error, not a silent no-match.
