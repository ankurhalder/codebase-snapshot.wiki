# codebase-snapshot 0.20.13

Turn a repository into a size-budgeted, validated snapshot for an LLM or an MCP client.

`codebase-snapshot` scans a repository, redacts secrets, packs the code into Markdown parts
under a hard byte budget, and writes a `manifest.json` that records every included file,
every skipped path and every truncated body. `validate` fails when the tree has moved since
the snapshot was written. The MCP server exposes the snapshot as 26 tools, so an agent reads
the validated artifact instead of walking the working tree.

## Quick start

    npx codebase-snapshot@0.20.13 init --yes
    npx codebase-snapshot@0.20.13 generate
    npx codebase-snapshot@0.20.13 validate

Or one command, from a clean checkout:

    npx codebase-snapshot@0.20.13 setup

The snapshot lands in `snapshot/` by default: `README.md`, `PROMPT.md`, `manifest.json`,
`parts/*.md`, and `reports/` (project tree, navigation, audit).

## What it gives you

- **A hard budget.** `maxPartBytes` is enforced per part; a file that cannot fit is a
  declared preview in `incomplete[]`, never a silently cut body.
- **A complete account.** Every scanned path is in `files[]` or `skipped[]` with a reason.
- **Redaction before writing.** Sensitive files stay out by default; secret values are masked
  without emitting an excerpt of the matched line.
- **A currentness check.** `validate` re-hashes the tree and detects drift; `health` audits the
  written artifact for lies, leaks and wasted tokens.
- **MCP and a browser.** `mcp` serves the snapshot over stdio or HTTP; `serve` provides a local
  page to generate, preview and download it.

## Wiki map

| Page | What it covers |
| :--- | :--- |
| [Installation](Installation) | Node requirements, npx, global and project installs, agent skill |
| [Getting Started](Getting-Started) | The first snapshot, output, validation, MCP |
| [CLI Reference](CLI-Reference) | Every command, option and exit code |
| [Configuration](Configuration) | Config discovery, budgets, artifacts, hooks, secrets |
| [Output and Manifest](Output-and-Manifest) | Directory layout and the manifest contract |
| [MCP Server](MCP-Server) | Transports, 26 tools, 7 prompts, resources and limits |
| [Agents and Automation](Agents-and-Automation) | `describe`, the skill, CI and hooks |
| [Security and Redaction](Security-and-Redaction) | Threat model, controls and residual risks |
| [Remote Repositories](Remote-Repositories) | `--remote`, SSRF rules, provenance |
| [Budgets and Retrieval](Budgets-and-Retrieval) | Byte/token budgets, slice, budget, context |
| [Serve and Browser](Serve-and-Browser) | The local page, API, zip and MCP mount |
| [Validation and Health](Validation-and-Health) | Drift, audit checks, signing |
| [Workspaces](Workspaces) | `--workspace`, `WORKSPACE.json`, member health |
| [Recipes](Recipes) | Copy-paste workflows for common jobs |
| [Troubleshooting](Troubleshooting) | The messages people actually hit |
| [FAQ](FAQ) | Short answers to common questions |
| [Upgrading](Upgrading) | From 0.12.14 to 0.20.13 |
| [Development](Development) | Repository layout, tests, release process |
| [Comparisons](Comparisons) | repomix, gitingest, code2prompt |
| [Architecture](Architecture) | How a run moves from scan to swap |

## Current release

This wiki is written for **0.20.13**, the MCP 2026-07-28 conformance release. Modern
Streamable HTTP requests now validate their routing headers before dispatch, cacheable
results carry the required hints, a missing modern resource is `-32602`, and the official
MCP v2 client drives both modern stdio and HTTP in the test suite. It also includes the
0.20.12 hardening: HTTP rate limiting and 413 flushing, Dockerfile continuation redaction,
a 16 MiB content-tool cap, 404 for a missing serve source, IPv6 remote literals and
brace-product bounds. See [Upgrading](Upgrading) and the
[changelog](https://github.com/ankurhalder/codebase-snapshot/blob/main/CHANGELOG.md).

The full documentation is generated from `docs/` at
https://ankurhalder.github.io/codebase-snapshot/. This wiki is the community-readable map;
the site is the canonical long-form reference.
