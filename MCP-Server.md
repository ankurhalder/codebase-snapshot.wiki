# MCP Server

`codebase-snapshot mcp` serves the validated snapshot to a Model Context Protocol client.
Reads come from `parts/` and `manifest.json`, not from the working tree, so excluded files
cannot be read back and redaction still applies.

## Transports

stdio (default):

    npx -y codebase-snapshot@0.20.12 mcp --cwd /path/to/repo

Streamable HTTP:

    npx -y codebase-snapshot@0.20.12 mcp --http --port 4789

The HTTP transport prints a bearer token; pass it as `Authorization: Bearer ...`. Loopback is
the default; a non-loopback bind requires a token. `--no-auth` is refused off loopback.
Legacy `GET /sse` and `POST /messages` are supported for older clients.

The server speaks legacy (`2025-11-25`, `2025-06-18`) and modern (`2026-07-28`) protocol eras,
never responds to notifications, caps a stdio line at 32 MiB, and runs at most four tool calls
in flight (`-32001` overload).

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
`-32000` rather than returning a truncated document.

## Security

Loopback by default; constant-time token comparison; CORS only for loopback and explicit
`--allow-origin`. The HTTP body cap is 2 MiB, a batch is capped at 100 messages, the rate
limit is 60 JSON-RPC messages per 10 s per address, sessions expire after 30 minutes, and at
most 64 sessions are stored. An empty batch is invalid (`-32600`); a batched initialize must
be alone.

MCP refuses executable configs and `includeSensitiveFiles: true`. Custom secret regexes are
bounded, and a rejected regex is an error, not a silent no-match.
