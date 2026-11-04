# codebase-snapshot documentation

> This wiki is closed. The documentation lives at the project site, where every page has a
> permanent URL, a sitemap entry and a Markdown twin for agents to read.

Why it moved: the same prose was maintained in three places (this wiki, `docs/` and the npm
README), and none of them was canonical. Keeping three copies meant documenting every change
three times or letting two of them rot. The site is generated from `docs/` in the repository, so
there is one source of truth again.

## Documentation

- [Getting started](https://codebase-snapshot.ankurhalder.com/install.html): install, every npm-compatible client, version pinning
- [CLI reference](https://codebase-snapshot.ankurhalder.com/cli.html): every command, option and exit code
- [Configuration](https://codebase-snapshot.ankurhalder.com/configuration.html): every setting, all 25 presets, budgets, hooks, secrets
- [Snapshot output](https://codebase-snapshot.ankurhalder.com/output.html): directory layout and the full manifest schema
- [AI agents](https://codebase-snapshot.ankurhalder.com/agent.html): the machine contract and the installable skill
- [Troubleshooting](https://codebase-snapshot.ankurhalder.com/troubleshooting.html): every message and what to do about it

## Guides

- [Feeding a codebase to ChatGPT, Claude or Cursor](https://codebase-snapshot.ankurhalder.com/how-to-feed-a-repo-to-claude.html)
- [Budgeting LLM context](https://codebase-snapshot.ankurhalder.com/how-to-context-budget.html)
- [vs repomix](https://codebase-snapshot.ankurhalder.com/vs-repomix.html)
- [vs gitingest](https://codebase-snapshot.ankurhalder.com/vs-gitingest.html)
- [vs code2prompt](https://codebase-snapshot.ankurhalder.com/vs-code2prompt.html)

## Source

- [Repository](https://github.com/ankurhalder/codebase-snapshot)
- [npm](https://www.npmjs.com/package/codebase-snapshot)
- [llms.txt](https://codebase-snapshot.ankurhalder.com/llms.txt): the agent-facing index
- [Changelog](https://github.com/ankurhalder/codebase-snapshot/blob/main/CHANGELOG.md)
