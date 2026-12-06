# Change Guard

`guard` answers one question after an edit: what did this change leave untouched?
It reports transitive consumers, candidate tests, affected routes and exported public symbols
that no documentation file mentions, then stops. A clean check is silent.

## Direct use

    npx codebase-snapshot@0.23.0 guard --changed
    npx codebase-snapshot@0.23.0 guard --diff origin/main
    npx codebase-snapshot@0.23.0 guard --paths src/auth.ts --format json

The default is the working tree against `HEAD`. `--paths` treats named repository-relative
paths as the change. `--diff <ref>` compares against a git ref. Documentation gaps are reported
only when the repository has a Markdown/reStructuredText/AsciiDoc surface and only for exported
symbols of at least three characters; the report adds `kind: "documentation"`, `symbols` and
`omitted.documentation`. The command accepts
`--depth` (default 3, max 8), `--max-results` (default 200), `--no-live`, `--no-cache` and
`--no-config`.

## Hook mode

    npx codebase-snapshot@0.23.0 guard --hook claude
    npx codebase-snapshot@0.23.0 guard --hook copilot
    npx codebase-snapshot@0.23.0 guard --hook codex
    npx codebase-snapshot@0.23.0 guard --hook raw

Hook mode reads one host payload from stdin and writes the host-shaped `additionalContext`, or
`{}` when there is nothing to report. It is fail-open: a malformed payload, an unreadable part, a
cancelled call or a repository config that cannot be used produces `{}` and a stderr note, so a
broken guard cannot fail the agent's turn.

Hook mode refuses **executable** repository configs (`snapshot.config.ts`, `.js`, `.mjs`,
`.cjs`) and applies the same server-safe checks as the MCP transport. JSON config is data and is
applied; an absolute or escaping `cwd` is refused.

## The portable plugin

The same skill and hook ship as an Agent Plugins 1.0 package. Install it from a native marketplace:

    /plugin marketplace add ankurhalder/codebase-snapshot
    /plugin install codebase-snapshot-change-guard@codebase-snapshot

Codex:

    codex plugin marketplace add ankurhalder/codebase-snapshot
    codex plugin add codebase-snapshot-change-guard@codebase-snapshot

Copilot CLI and Devin:

    copilot plugin install ankurhalder/codebase-snapshot:agent-plugin
    devin plugins install ankurhalder/codebase-snapshot#agent-plugin

The hook pins `codebase-snapshot@0.23.0`. The machine needs Node.js 18+ and `npx`.

## Reading `--format json`

- `changed`: paths the guard treated as the change set, including deletions.
- `gaps`: objects with `kind` (`consumer`, `test` or `route`), `path`, and optional
  `distance`, `via`, `confidence`, `covers` and `methods`.
- `confidence`: `symbol-pruned` when the traversal matched changed symbols;
  `file-import` when it could only follow file-level imports. Treat the second as a candidate list.
- `trust.coverage`: `partial` means the traversal hit a depth or file limit. Say so.
- `truncated` and `omitted`: what the cap removed, by kind.

## Limits

The guard is a static check, not runtime coverage. Dynamic imports, reflection, generated code and
files outside the snapshot can be invisible. It never repeats a file the change already touched,
and a clean report means no gap was found within its stated bounds — not proof that none exists.

Full guide: https://github.com/ankurhalder/codebase-snapshot/blob/main/docs/guard.md
