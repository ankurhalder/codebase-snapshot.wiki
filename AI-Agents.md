# AI Agents

This package is built to be driven by an agent that has never seen it. Two things ship inside the
tarball for exactly that: a machine-readable contract and an installable skill.

## The contract

```bash
npx @ankurhalder/codebase-snapshot@latest describe --format json
```

Returns the invocation that works, the six-step workflow with an `expect` for each step, every
option with its default and which commands it applies to, the presets, the artifacts, the config
file names and the exit codes. `appliesTo` is generated from the same table the CLI enforces, so
the contract cannot drift from the parser.

## The skill

```bash
npx @ankurhalder/codebase-snapshot@latest skill                    # print it
npx @ankurhalder/codebase-snapshot@latest skill --install          # into the two registries
npx @ankurhalder/codebase-snapshot@latest skill --install --target claude
```

| Target | Writes |
| :--- | :--- |
| `claude` | `.claude/skills/codebase-snapshot/SKILL.md` |
| `cursor` | `.cursor/rules/codebase-snapshot.mdc` |
| `all` (default) | both |

Both are **registries keyed by skill name**, so the file cannot be mistaken for your project's own
documentation.

The install does **not** write `AGENTS.md`. That file is your repository's agent contract — build
commands, conventions, house rules — and a tool has no business editing it. Print the skill and
paste it if you want it there, so the commit is yours:

```bash
npx @ankurhalder/codebase-snapshot@latest skill >> AGENTS.md
```

Installing is idempotent, and whatever it *creates* is appended to `.gitignore` in the same run, so
an install leaves `git status` unchanged. A file that already existed is never ignored.

## The workflow an agent should follow

```bash
npx @ankurhalder/codebase-snapshot@latest --version             # verify it runs
npx @ankurhalder/codebase-snapshot@latest describe --format json # read the contract
npx @ankurhalder/codebase-snapshot@latest init --yes             # optional config
npx @ankurhalder/codebase-snapshot@latest generate               # write ./snapshot/
npx @ankurhalder/codebase-snapshot@latest validate               # exit 0 = trustworthy
```

Then read `snapshot/parts/*.md`, `snapshot/manifest.json` and `snapshot/reports/audit.md`, in that
order.

There is a test that does exactly this, against a fresh eight-file Django project, and asserts the
detected preset, that every file is either included or explained in `skipped[]`, and that
`validate` exits 0. If an agent following the published instructions would fail, that test fails.

## Parsing it safely

- **stdout is the payload.** With `--format json` stdout is pure JSON; every progress line goes to
  stderr. Redirect `2>/dev/null` and pipe stdout straight into `jq`.
- **Exit codes mean what they say.** `0` success, `1` drift or a refused/failed generation
  (nothing was written), `2` usage error. `explain` is the deliberate exception: it exits 0
  whenever it can answer, and the verdict is the `included` field.
- **A flag that does not apply is an error.** `validate --watch` exits 2 rather than pretending to
  watch. The message names the commands that do accept it.

## Prompting tips

- Give the agent the **manifest**, not the whole snapshot, when it needs orientation. 118 files
  collapse to a few hundred lines of index.
- `--max-part-bytes` is your context budget. For a 128k-token window, `120k` bytes is a safe part.
- Ask for `validate` after every `generate` in a loop; if it exits 1, the source moved and the
  context is stale.
- Sensitive files never enter the snapshot; ask `explain .env` to confirm it was skipped
  deliberately rather than silently.

## When it refuses

| Situation | What to do |
| :--- | :--- |
| `Refusing to replace outDir` | the directory was not written by this tool. Remove it yourself or point `--out-dir` elsewhere. |
| `The config file could not be read` | fix or delete the config. The tool will not run on a silent fallback to defaults. |
| ``--watch does not apply to `validate`…`` | the flag belongs to a different command; the message lists the ones that accept it. |
| `Unknown preset` | `describe` lists the 25 valid names. |
