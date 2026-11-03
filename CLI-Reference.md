# CLI Reference

```
codebase-snapshot [command] [options]
snap [command] [options]          # same executable, shorter name
```

`generate` is the default command: `codebase-snapshot` with no arguments generates.

## Commands

| Command | Alias | Does |
| :--- | :--- | :--- |
| `generate` | *(default)* | Write the snapshot |
| `validate` | `check` | Compare the snapshot with disk; exit 1 on drift |
| `report` | | Print what the manifest says about itself (no re-scan) |
| `init` | | Write a commented config |
| `explain <path>` | | Show how one path would be treated |
| `diff <a> <b>` | | Compare two snapshots |
| `describe` | | Print the machine-readable contract |
| `skill` | | Print or install the agent skill |

## Options

| Flag | Applies to | Default | Notes |
| :--- | :--- | :--- | :--- |
| `--out-dir <path>` | generate, validate, report, explain, init | `snapshot` | absolute paths allowed; a directory this tool did not write is refused |
| `--max-part-bytes <n>` | generate, validate, report, explain, init | `307200` | accepts `120k`, `1.5mb`, `120000`; minimum 4096 |
| `--large-file-bytes <n>` | generate, validate, report, explain | `204800` | above this a file becomes a head/tail preview |
| `--max-monolith-bytes <n>` | generate, validate, report, explain | unset | skip the monolith when it would exceed this |
| `--include-monolith` | generate, validate, report, explain | off | also write `full-codebase.{md,json}` |
| `--include-sensitive-files` | generate, validate, report, explain, init | off | emit `.env` / `*.pem` / `.npmrc` (values still redacted) |
| `--skip-artifacts <names>` | generate, validate, report, explain, init | unset | `readme`, `manifest`, `parts`, `navigation`, `projectTree`, `audit`, `monolith` |
| `--only-artifacts <names>` | generate, validate, report, explain, init | unset | the complement of `--skip-artifacts` |
| `--format <text\|json>` | every command | `text` | JSON to stdout, progress to stderr |
| `--cwd <path>` | generate, validate, report, explain, init, skill | process cwd | must exist and be a directory (exit 2 otherwise) |
| `--dry-run` | generate, init | off | compute everything, write nothing; still runs the output-directory guard |
| `--watch` | generate | off | re-generate on change, reloading the config |
| `--no-config` | generate, validate, report, explain | off | ignore the config file entirely |
| `--preset <name>` | init | detected | one of the 25 presets; unknown names are a usage error |
| `--include` / `--exclude <globs>` | init | unset | recorded into the generated config |
| `--yes` / `--minimal` / `--force` | init | off | no prompts / only non-defaults / overwrite |
| `--install` / `--target <name>` | skill | off / `all` | write the skill: `agents`, `claude`, `cursor`, `all` |

A flag that does not apply to the command is a usage error (exit 2), not a silent no-op. The
message names the commands that do accept it.

## Exit codes

| Code | Meaning |
| :--- | :--- |
| `0` | success; for `validate`, no drift |
| `1` | drift, or generation refused/failed (nothing was written) |
| `2` | usage error: unknown flag or command, bad value, wrong argument count |

`explain` is the deliberate exception: it exits `0` whenever it can answer, and the verdict is the
`included` field.

## Worked examples

```bash
# A 120k-byte budget, into a nested directory
codebase-snapshot generate --max-part-bytes 120k --out-dir docs/context

# Only the parts, no reports or manifest
codebase-snapshot generate --only-artifacts parts

# Compare yesterday with today
codebase-snapshot diff snapshot-old snapshot

# Why is this file not in the snapshot?
codebase-snapshot explain src/vendor/legacy.js

# Machine-readable everything
codebase-snapshot describe --format json | jq '.options[] | select(.appliesTo|contains("init"))'
```

## Streams

Progress goes to **stderr**; payloads go to **stdout**. `--format json` therefore stays parseable
when you redirect `2>/dev/null`.
