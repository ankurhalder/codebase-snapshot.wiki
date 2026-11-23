# Agents and Automation

An agent should not guess commands. The package ships three machine-readable surfaces and one
installable skill.

## describe

    npx codebase-snapshot@0.20.13 describe --format json

The contract includes invocation, an ordered workflow, every command, every option with its
default, exit codes, presets, artifacts, config settings, output layout, safety rules and the
MCP tool list. A test compares the option defaults with a real `generate --dry-run`, so the
contract cannot drift silently.

## The skill

    npx codebase-snapshot@0.20.13 skill
    npx codebase-snapshot@0.20.13 skill --install

`--install` writes `.claude/skills/codebase-snapshot/SKILL.md` and
`.cursor/rules/codebase-snapshot.mdc`, adds them to `.gitignore`, and never edits `AGENTS.md`.
The canonical text lives in `src/agent/skill.ts`; do not hand-edit an installed copy.

## MCP

    {
      "mcpServers": {
        "codebase-snapshot": {
          "command": "npx",
          "args": ["-y", "codebase-snapshot@0.20.13", "mcp", "--cwd", "/abs/path/to/repo"]
        }
      }
    }

The server reads the snapshot. Generate before asking content questions. `snapshot_status`
says whether a snapshot exists and whether the tree moved.

## CI

A non-interactive job should name its command:

    npx -y codebase-snapshot@0.20.13 init --yes
    npx -y codebase-snapshot@0.20.13 generate
    npx -y codebase-snapshot@0.20.13 validate
    npx -y codebase-snapshot@0.20.13 health --strict

`--format json` keeps stdout parseable; progress is on stderr. Exit `1` fails the job on
drift or a failed audit; exit `2` is a usage error.

## Hooks

`hooks.afterGenerate` runs after the swap. It can write an extra artifact or notify a system,
but it runs in the process working directory and is CLI-only. Keep it short; a long hook
delays the next command and the lock is held until it settles.

## Pre-commit

    npx codebase-snapshot@0.20.13 init --install-hook

The hook refuses to replace a foreign `pre-commit`. It checks that the snapshot is current
before a commit; use `--no-verify` only when you know why.
