# codebase-snapshot 0.22.4

Turn a repository into a size-budgeted, validated snapshot for an LLM or an MCP client.

`codebase-snapshot` scans a repository, redacts secrets, packs the code into Markdown parts
under a hard byte budget, and writes a `manifest.json` that records every included file,
every skipped path and every truncated body. `validate` fails when the tree has moved since
the snapshot was written. The MCP server serves the repository as seven tools, live by default:
an agent reuses a current manifest, overlays uncommitted edits in memory, or scans the tree when
no snapshot exists, so excluded files stay out and redaction still applies. `snapshot_context`
starts an explicit symbol at its declaration span or a requested line range, removes hidden
instructions, and returns a context receipt that hashes what was shown. The bundled **Change
Guard** reports the consumers, tests, routes and undocumented public symbols an edit did not
touch, and stays silent when the change is complete.

## Quick start

    npx codebase-snapshot@0.22.4 init --yes
    npx codebase-snapshot@0.22.4 generate
    npx codebase-snapshot@0.22.4 validate
    npx codebase-snapshot@0.22.4 guard --changed

Or one command, from a clean checkout:

    npx codebase-snapshot@0.22.4 setup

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
- **A guard for the change.** `guard` reports untouched consumers, candidate tests, affected
  routes and undocumented public symbols; the plugin can run it after every edit and stays silent
  when nothing is left.
- **Evidence, not file heads.** `snapshot_context` uses parsed declaration spans or explicit
  ranges, filters hidden instructions, and returns a SHA-256 context receipt (optionally Ed25519
  signed) that a reviewer can verify.
- **Guides by intent.** [Repo to LLM](https://ankurhalder.github.io/codebase-snapshot/repo-to-llm.html),
  [codebase to Markdown](https://ankurhalder.github.io/codebase-snapshot/codebase-to-markdown.html)
  and [codebase prompt](https://ankurhalder.github.io/codebase-snapshot/codebase-prompt.html) cover
  the three queries this tool answers most often. The
  [codebase context tools comparison](https://ankurhalder.github.io/codebase-snapshot/codebase-context-tools.html)
  shows which tool fits which job.

## Wiki map

| Page | What it covers |
| :--- | :--- |
| [Installation](Installation) | Node requirements, npx, global and project installs, agent skill |
| [Getting Started](Getting-Started) | The first snapshot, output, validation, MCP |
| [CLI Reference](CLI-Reference) | Every command, option and exit code |
| [Configuration](Configuration) | Config discovery, budgets, artifacts, hooks, secrets |
| [Output and Manifest](Output-and-Manifest) | Directory layout and the manifest contract |
| [MCP Server](MCP-Server) | Transports, the seven tools, prompts, resources and limits |
| [Agents and Automation](Agents-and-Automation) | `describe`, the skill, CI and hooks |
| [Change Guard](Change-Guard) | The post-edit check, hook mode and the portable plugin |
| [Security and Redaction](Security-and-Redaction) | Threat model, controls and residual risks |
| [Remote Repositories](Remote-Repositories) | `--remote`, SSRF rules, provenance |
| [Budgets and Retrieval](Budgets-and-Retrieval) | Byte/token budgets, slice, budget, context |
| [Serve and Browser](Serve-and-Browser) | The local page, API, zip and MCP mount |
| [Validation and Health](Validation-and-Health) | Drift, audit checks, signing |
| [Workspaces](Workspaces) | `--workspace`, `WORKSPACE.json`, member health |
| [Recipes](Recipes) | Copy-paste workflows for common jobs |
| [Troubleshooting](Troubleshooting) | The messages people actually hit |
| [FAQ](FAQ) | Short answers to common questions |
| [Upgrading](Upgrading) | From 0.12.14 and 0.20.x to 0.22.4 |
| [Development](Development) | Repository layout, tests, release process |
| [Comparisons](Comparisons) | repomix, gitingest, code2prompt |
| [Architecture](Architecture) | How a run moves from scan to swap |

## Current release

This wiki is written for **0.22.4**, the Change Guard hardening release. The seven MCP tools are
unchanged: `snapshot_impact`, `snapshot_context`, `snapshot_locate`, `snapshot_read`,
`snapshot_validate`, `snapshot_explain` and `snapshot_generate`. Reads are live by default, so
`impact` and `brief` work without a prior generate, and every answer carries a trust envelope
naming its index source and freshness.

0.22 added `guard` and the portable plugin; 0.22.4 hardens the automatic surfaces: hooks refuse
executable repository configs and stay fail-open, `health` accepts `--no-config`, part reads
verify their recorded digest, diff redaction covers both sides of a hunk, and the redactor handles
Dockerfile fallbacks, YAML collections and JSON arrays. The modern `2026-07-28` transport rules are
unchanged: routing headers are validated before dispatch, cacheable results carry
`ttlMs`/`cacheScope`, and a missing modern resource is `-32602`. See [Upgrading](Upgrading) and
the [changelog](https://github.com/ankurhalder/codebase-snapshot/blob/main/CHANGELOG.md).

The full documentation is generated from `docs/` at
https://ankurhalder.github.io/codebase-snapshot/. This wiki is the community-readable map;
the site is the canonical long-form reference.
