# MCP Server

`codebase-snapshot mcp` serves the repository to a Model Context Protocol client. Reads are live by
default: a current `snapshot/manifest.json` is reused, uncommitted edits and new files are overlaid
in memory, or a confined scan runs when no snapshot exists. It never writes into the repository
unless `snapshot_generate` is called, and redaction still applies to every read. The server is
listed in the official MCP Registry as `io.github.ankurhalder/codebase-snapshot`.

## Context and receipts

`snapshot_context` accepts a question, files, symbols or explicit `ranges`. An explicit symbol
starts at its parsed declaration span; a range is numbered from the requested line. Hidden HTML
comments that look like AI instructions, zero-width characters and bidi controls are removed
before a body is returned and named in `security`. The response carries a deterministic
`receipt`: per-chunk SHA-256 plus a canonical digest over chunks, omissions, security findings
and trust. Set `signReceipt: true` with `SNAPSHOT_SIGNING_KEY` configured to add an Ed25519
signature; without a key the request fails rather than pretending it is signed.

## Transports

stdio (default):

    npx -y codebase-snapshot@0.22.2 mcp --cwd /path/to/repo

Streamable HTTP:

    npx -y codebase-snapshot@0.22.2 mcp --http --port 4789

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

The server exposes seven tools. Only `snapshot_generate` writes; the other six are marked
`readOnlyHint`.

| Tool | What it answers | Writes |
| :--- | :--- | :--- |
| `snapshot_impact` | What does this change reach? Symbol-pruned callers, routes, cycles, candidate tests and optional snippets. Omitting `paths` and `base` compares the working tree with `HEAD`. | no |
| `snapshot_context` | What should be read for this task? A ranked, budgeted selection with a plan and omissions. | no |
| `snapshot_locate` | Where is this path, symbol, route or test? File, part and line hints without loading the part. | no |
| `snapshot_read` | Read a bounded window from a part, with `nextFromLine`. | no |
| `snapshot_validate` | Is the snapshot current? `status`, `validate` or `health`, including what is missing. | no |
| `snapshot_explain` | Why is this path here or absent? Inclusion, skip reason, redaction and callers. | no |
| `snapshot_generate` | Write the snapshot, or preview it with `dryRun: true`. | yes |

An `outDir` tool argument must resolve inside the served repository, and the project's configured
`outDir`/`tmpDir` are confined to that root too. Responses are bounded: file windows default to
200 lines, a single response is capped at 64 KiB, and content tools refuse a part above 16 MiB.
Every result carries a `trust` envelope: index source, freshness, coverage, redaction count and
any explicit reason the answer is partial. A part read verifies the recorded SHA-256 and byte
size first; a missing or tampered part falls back to live bytes and marks the result `partial`.
`snapshot_context` returns numbered lines and says when a window was truncated.

## Prompts

Seven prompts: `orient`, `keep-current`, `audit`, `review`, `explain`, `onboard`,
`security-review`. They are workflows, not magic; each names the tools it expects, and a test
holds the two lists together.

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
bounded, and a rejected regex is an error, not a silent no-match. Cancellation stops the
analysis worker; stateless HTTP notifications still find their call when `clientInfo` was only
sent on the call, not on the cancellation.
