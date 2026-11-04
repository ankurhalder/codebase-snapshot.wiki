# Installation

## The one command you need

```bash
npx @ankurhalder/codebase-snapshot@latest generate
```

`npx` downloads the package, runs it once and caches it. Nothing is added to your project and no
global install is left behind.

## Pin the version when reproducibility matters

An unpinned `@latest` means two machines can generate different snapshots from the same source,
because a newer generator may format differently.

```bash
npx @ankurhalder/codebase-snapshot@4 generate     # same major version everywhere
npm install -D @ankurhalder/codebase-snapshot@4  # or as a dev dependency
```

## Package managers

| Client | Install | Run |
| :--- | :--- | :--- |
| npm | `npm install -D @ankurhalder/codebase-snapshot` | `npx codebase-snapshot` |
| pnpm | `pnpm add -D @ankurhalder/codebase-snapshot` | `pnpm exec codebase-snapshot` |
| yarn (classic or Berry) | `yarn add -D @ankurhalder/codebase-snapshot` | `yarn codebase-snapshot` |
| bun | `bun add -d @ankurhalder/codebase-snapshot` | `bun run codebase-snapshot` |

Every client installs the same published tarball and runs the same executable. Both
`codebase-snapshot` and `snap` are shipped and point at the same file, so existing scripts keep
working.

## Scaffolding a project

```bash
npm create codebase-snapshot              # interactive
npm create codebase-snapshot -- --yes     # accept defaults, no prompts
```

This writes a config, adds `snapshot` / `snapshot:validate` scripts to `package.json` and appends
`snapshot/` and `snapshot.tmp/` to `.gitignore`. It tells you when it does any of those things, and
refuses to overwrite an existing config without `--force`.

## Verify the install

```bash
npx @ankurhalder/codebase-snapshot@latest --version    # prints v4.1.1 or newer
npx @ankurhalder/codebase-snapshot@latest describe     # the full contract, in text
```

If `--version` prints nothing and exits 0, you almost certainly have a stale global copy
shadowing the registry one:

```bash
npm ls -g --depth=0 | grep codebase-snapshot
npm rm -g @ankurhalder/codebase-snapshot
```

## Programmatic use

```js
import { generateSnapshot, validateSnapshot } from "@ankurhalder/codebase-snapshot";

const manifest = generateSnapshot({ cwd: process.cwd(), maxPartBytes: "120k" });
console.log(manifest.counts.totalFiles);
```

CommonJS works too (`require("@ankurhalder/codebase-snapshot")`). The package ships ESM, CJS and
type definitions for both.

## Requirements

- **Node.js 18 or newer.**
- One runtime dependency: `typescript`. If your environment prunes runtime dependencies from
  `node_modules`, AST analysis degrades to structural summaries — the snapshot still generates,
  and `summaryQuality` says which you got.
