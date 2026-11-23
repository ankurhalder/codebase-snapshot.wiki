# Installation

`codebase-snapshot` is a Node.js package. Node **18 or newer** is required; the only runtime
dependency is `typescript`.

## Run it without installing

    npx codebase-snapshot@0.20.13 generate

Pin the exact version when the same build must run everywhere. Before 1.0, npm's caret on a
0.x version pins the minor, not the patch, so a bare `@latest` can change underneath you.

## Install it in a project

    npm install --save-dev codebase-snapshot
    npx codebase-snapshot init --yes
    npx codebase-snapshot generate

`init --yes` writes `snapshot.config.json`, adds `snapshot` and `snapshot:validate` npm
scripts, adds the devDependency and adds `/snapshot/` and `/snapshot.tmp/` to `.gitignore`.
It does not install dependencies; the printed hint tells you the command for the package
manager it detected.

## Global install

    npm install -g codebase-snapshot
    snapshot generate

`snapshot` and `codebase-snapshot` are aliases of the same executable. `codebase-snapshot` is
the canonical name to script against; `snapshot` is the short form a global install provides.

## First run without a command word

In a project with no config, a bare `npx codebase-snapshot` asks one question and sets the
project up. With no terminal it exits `2` rather than generating with defaults nobody chose.
For unattended use, name what you want:

    npx codebase-snapshot@0.20.13 --autopilot
    npx codebase-snapshot@0.20.13 setup --no-install
    npx codebase-snapshot@0.20.13 init --yes && npx codebase-snapshot@0.20.13 generate

## The agent skill

    npx codebase-snapshot@0.20.13 skill             # print it
    npx codebase-snapshot@0.20.13 skill --install   # write both registries

`--install` writes `.claude/skills/codebase-snapshot/SKILL.md` and
`.cursor/rules/codebase-snapshot.mdc` and gitignores them. It never writes `AGENTS.md`; paste
the printed skill into that file yourself if you want it there.

## Docker and other package managers

The package is published on npm, so npm, pnpm, Yarn (classic and Berry) and Bun can install it.
For a container, `node:22-slim` plus `npx codebase-snapshot@0.20.13` is enough; `serve` and
`mcp --http` bind loopback by default. See the deploy guide in `docs/deploy.md`.

## Verify the install

    npx codebase-snapshot@0.20.13 --version
    npx codebase-snapshot@0.20.13 describe --format json

`--version` prints the build. `describe` prints the machine-readable contract: commands,
options, defaults, exit codes, presets, artifacts and MCP tools.
