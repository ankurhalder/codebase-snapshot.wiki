# Comparisons

The project is a **budgeted, validated, multi-part** snapshot with a manifest. It is not the
only tool in this space. These notes are deliberately short; the detailed pages are in
`docs/vs-*.md`.

## repomix

repomix packs a repository into one file (XML, Markdown or JSON), can split by size, and can
fetch a GitHub URL. It is mature and has a large ecosystem. This project differs by writing
multiple parts under a hard byte budget, a manifest that records every included and skipped
path, an explicit `incomplete[]`, and `validate`/`health` commands. It also supports
`--remote` (HTTPS, or `file://` with `--allow-private`), so remote input is no longer a
difference; the MCP server still serves a local root rather than fetching on demand.

## gitingest

gitingest is a hosted/pip tool that turns a repository URL into a digest with no local install.
It is the shortest path when you have nothing installed. This project needs Node and git for
`--remote`, but gives you a local, reproducible manifest, redaction, drift detection and MCP.

## code2prompt

code2prompt is a Rust CLI with templates and token counts. This project focuses on a validated
artifact and an agent-facing MCP surface rather than template rendering. Both are reasonable
for one-shot prompts; choose based on whether you need a manifest and drift checks.

## What is actually different

- A hard per-part byte ceiling, not only a total.
- Every skipped path has a reason; every preview has ranges.
- A machine contract (`describe --format json`) and seven focused MCP tools.
- `validate` and `health` as first-class commands.
- Redaction before writing, with a health re-scan.

Use the tool that matches your workflow. The comparison pages are not a claim that one tool
is universally better.
