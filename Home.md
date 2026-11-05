# codebase-snapshot documentation

> This wiki is closed. The documentation lives at the project site, where every page has a
> permanent URL, a sitemap entry and a Markdown twin for agents to read.

Why it moved: the same prose was maintained in three places (this wiki, `docs/` and the npm
README), and none of them was canonical. Keeping three copies meant documenting every change
three times or letting two of them rot. The site is generated from `docs/` in the repository, so
there is one source of truth again.

## The command

As of **0.9.2** the short command is `snapshot` (it replaced the old `snap` alias), and the bare
command does the first run for you:

```bash
snapshot                          # detect the project, set it up, generate
npx codebase-snapshot --autopilot # the same with no questions, for CI and agents
```

In a project with no configuration it reports the preset it detected and the file that decided it,
asks once, then writes the config, adds the npm scripts and devDependency, installs and generates.
A project that is already configured, or that has generated before, just generates. With no
terminal and no `--autopilot` a first run exits 2 rather than guessing.

`codebase-snapshot` remains the canonical name; `snapshot` is what a global install puts on your
`PATH`.

## Documentation

- [Getting started](https://ankurhalder.github.io/codebase-snapshot/install.html): install, every npm-compatible client, version pinning, the first run
- [CLI reference](https://ankurhalder.github.io/codebase-snapshot/cli.html): every command, option and exit code
- [Configuration](https://ankurhalder.github.io/codebase-snapshot/configuration.html): every setting, all 25 presets, budgets, hooks, secrets
- [Snapshot output](https://ankurhalder.github.io/codebase-snapshot/output.html): directory layout and the full manifest schema
- [AI agents](https://ankurhalder.github.io/codebase-snapshot/agent.html): the machine contract and the installable skill
- [Troubleshooting](https://ankurhalder.github.io/codebase-snapshot/troubleshooting.html): every message and what to do about it

## Guides

- [Feeding a codebase to ChatGPT, Claude or Cursor](https://ankurhalder.github.io/codebase-snapshot/how-to-feed-a-repo-to-claude.html)
- [Budgeting LLM context](https://ankurhalder.github.io/codebase-snapshot/how-to-context-budget.html)
- [vs repomix](https://ankurhalder.github.io/codebase-snapshot/vs-repomix.html)
- [vs gitingest](https://ankurhalder.github.io/codebase-snapshot/vs-gitingest.html)
- [vs code2prompt](https://ankurhalder.github.io/codebase-snapshot/vs-code2prompt.html)

## Source

- [Repository](https://github.com/ankurhalder/codebase-snapshot)
- [npm](https://www.npmjs.com/package/codebase-snapshot)
- [llms.txt](https://ankurhalder.github.io/codebase-snapshot/llms.txt): the agent-facing index
- [Changelog](https://github.com/ankurhalder/codebase-snapshot/blob/main/CHANGELOG.md)