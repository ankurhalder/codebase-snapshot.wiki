# Getting Started

This page takes a repository from no configuration to a validated snapshot and an MCP client.

## 1. Create a config

    cd /path/to/repo
    npx codebase-snapshot@0.21.0 init --yes

`--yes` accepts every default. The wizard writes `snapshot.config.json`, adds npm scripts,
adds the devDependency and updates `.gitignore`. If the repository already has a config it
keeps it; `--force` replaces it.

## 2. Generate

    npx codebase-snapshot@0.21.0 generate

A normal run prints progress to stderr and writes:

    snapshot/
      README.md
      PROMPT.md
      manifest.json
      parts/part-001.md ...
      reports/project-tree.md
      reports/navigation.md
      reports/audit.md

The output directory is replaceable only when this tool wrote it. A foreign directory is
refused, not erased. See [Output and Manifest](Output-and-Manifest).

## 3. Validate

    npx codebase-snapshot@0.21.0 validate

Exit `0` means the recorded tree still matches disk. Exit `1` means drift: a file changed, a
skip reason changed, an artifact was edited, or the config digest moved. Regenerate rather
than hand-editing `manifest.json`.

## 4. Audit the artifact

    npx codebase-snapshot@0.21.0 health --deep

`health` checks hashes, artifact inventory, body replay, redaction, host paths, token fit,
skip accounting and freshness. `--strict` turns warnings into a non-zero exit.

## 5. Use it from an agent

stdio MCP:

    npx -y codebase-snapshot@0.21.0 mcp

HTTP MCP:

    npx -y codebase-snapshot@0.21.0 mcp --http --port 4789

The server prints the bearer token once. In an MCP client configuration, pass the same `--cwd`
you generated from, or `--root` per tool call. The read tools serve the snapshot, so an
excluded file cannot be read back and a redacted value stays redacted.

## 6. Try the browser page

    npx codebase-snapshot@0.21.0 serve

Open the printed URL, paste the token once, and generate or inspect the snapshot from the
page. The MCP endpoint is mounted at `/mcp` on the same port.

## Typical project setup

    // snapshot.config.json
    {
      "preset": "node-lib",
      "outDir": "snapshot",
      "maxPartBytes": "292k",
      "excludePatterns": ["dist/**", "coverage/**"],
      "artifacts": { "diff": false, "log": false, "tokenTree": false }
    }

All settings and defaults are in [Configuration](Configuration).

## Next

- [MCP Server](MCP-Server) for the seven tools and the live index.
- [Budgets and Retrieval](Budgets-and-Retrieval) for fitting a context window.
- [Security and Redaction](Security-and-Redaction) before sharing a snapshot.
