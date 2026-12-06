# Serve and Browser

`serve` starts a local web page, a small API, and the MCP endpoint on one port.

    npx codebase-snapshot@0.22.6 serve
    npx codebase-snapshot@0.22.6 serve --port 4788 --token my-token

It prints the URL and a token. The token is generated per run unless `--token` is passed;
`--no-auth` is refused on a non-loopback bind. The page asks for the token once and keeps it
in browser storage.

## What the page does

- Generate a full, sliced or budgeted snapshot from the served repository.
- Preview `PROMPT.md` (first 64 KiB) and browse the file/part list.
- Run `health` on what it just wrote and show the score.
- Download a zip of the manifest-declared inventory only.
- Serve the same MCP tools at `/mcp`.

The page uses `textContent` for manifest data; it never injects repository text as HTML.

## API

All `/api/*` calls require `Authorization: Bearer <token>`.

| Endpoint | Method | Purpose |
| :--- | :--- | :--- |
| `/api/generate` | POST | `{ source, mode, question, budgetTokens }`; local path or remote URL. |
| `/api/snapshot` | GET | Manifest and preview for a snapshot path. |
| `/api/snapshot.zip` | GET | Manifest-declared files only. |
| `/api/health` | GET | Audit a snapshot path. |
| `/healthz` | GET | Liveness; no token. |
| `/mcp`, `/sse`, `/messages` | - | MCP transports. |

A local `source` must be inside the served directory. A missing path is `404`; an escape is
`403`. A remote source uses the same SSRF rules as `--remote`; a clone is kept for later reads
and removed on shutdown.

## Limits

The API body cap is 64 KiB, two generations can run at once, the page rate limit is 120
requests per 10 s per address, and the MCP mount keeps its own 2 MiB body cap. These are
bounded work, not a substitute for the token.

## Deployment

For a remote host, use `--host` with a token or `--no-auth` only on a trusted loopback
proxy. `docs/deploy.md` has a systemd example. The page is a local administration surface;
do not expose it to the public internet without an authenticating proxy.

The container entrypoint serves `SNAPSHOT_CWD` (default `/app`). To keep snapshots on a volume,
mount it and set `SNAPSHOT_CWD: /data`; `serve` then accepts `/data` and any subdirectory. Without
the override, `/data` is correctly outside the served root and the API answers HTTP 403.
