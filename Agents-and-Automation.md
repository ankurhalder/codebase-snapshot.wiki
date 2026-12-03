# Agents and Automation

An agent should not guess commands. The package ships three machine-readable surfaces and one
installable skill.

## describe

    npx codebase-snapshot@0.22.1 describe --format json

The contract includes invocation, an ordered workflow, every command, every option with its
default, exit codes, presets, artifacts, config settings, output layout, safety rules and the
MCP tool list. A test compares the option defaults with a real `generate --dry-run`, so the
contract cannot drift silently.

## The skill

    npx codebase-snapshot@0.22.1 skill
    npx codebase-snapshot@0.22.1 skill --install

`--install` writes the portable `.agents/skills` target plus the Claude and Cursor registries,
adds them to `.gitignore`, and never edits `AGENTS.md`. The canonical text lives in
`src/agent/skill.ts`; do not hand-edit an installed copy.

## MCP

    {
      "mcpServers": {
        "codebase-snapshot": {
          "command": "npx",
          "args": ["-y", "codebase-snapshot@0.22.1", "mcp", "--cwd", "/abs/path/to/repo"]
        }
      }
    }

Reads are live by default: a current snapshot is reused, uncommitted edits are overlaid in
memory, and a generate is optional. The seven tools are `snapshot_impact`, `snapshot_context`,
`snapshot_locate`, `snapshot_read`, `snapshot_validate`, `snapshot_explain` and
`snapshot_generate`; only the last one writes.

## Change Guard

`guard` reports the consumers, tests and routes a change left untouched. Hook mode is designed
for agent hosts and stays fail-open:

    npx codebase-snapshot@0.22.1 guard --hook claude
    npx codebase-snapshot@0.22.1 guard --changed --format json

The portable plugin installs the same skill and hook:

    /plugin marketplace add ankurhalder/codebase-snapshot
    /plugin install codebase-snapshot-change-guard@codebase-snapshot

See [Change Guard](Change-Guard).

## CI

A non-interactive job should name its command:

    npx -y codebase-snapshot@0.22.1 init --yes
    npx -y codebase-snapshot@0.22.1 generate
    npx -y codebase-snapshot@0.22.1 validate
    npx -y codebase-snapshot@0.22.1 health --strict

`--format json` keeps stdout parseable; progress is on stderr. Exit `1` fails the job on
drift or a failed audit; exit `2` is a usage error.

## Hooks

`hooks.afterGenerate` runs after the swap. It can write an extra artifact or notify a system,
but it runs in the process working directory and is CLI-only. Keep it short; a long hook
delays the next command and the lock is held until it settles.

## Pre-commit

    npx codebase-snapshot@0.22.1 init --install-hook

The hook refuses to replace a foreign `pre-commit`. It checks that the snapshot is current
before a commit; use `--no-verify` only when you know why.
