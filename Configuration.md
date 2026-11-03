# Configuration

Everything works with no config at all. This page is for when the defaults do not fit.

## Where the config can live

First match wins:

1. `snapshot.config.ts`
2. `snapshot.config.js`
3. `snapshot.config.mjs`
4. `snapshot.config.cjs`
5. `snapshot.config.json`
6. `.snapshotrc` / `.snapshotrc.json`
7. `package.json` → `"snapshot"` key

The extension decides how it loads: `.cjs` is CommonJS and must use `module.exports`; `.mjs` and
`.ts` are ESM and use `export default`; `.js` follows your package `type`, with syntax detection
when it is unset. A `.json` config is inert — it cannot express a RegExp or a function. A
`.ts`/`.js`/`.mjs`/`.cjs` config **is imported and executed**, so do not run the tool in a
checkout you do not trust without `--no-config`.

## Generate the full file

```bash
npx @ankurhalder/codebase-snapshot@latest init --yes
```

It writes **every** setting at its current value, commented and grouped. In a CommonJS project it
writes `.mjs` instead, because Node refuses `export default` there.

## The settings that matter

```js
export default {
  // Where the snapshot goes. Must not be the repo root, and must be a directory
  // this tool wrote (or an empty one).
  outDir: "snapshot",
  tmpDir: "snapshot.tmp",

  // Hard ceiling per part. "300k", 307200 and "1.5mb" are all accepted.
  maxPartBytes: "120k",

  // Above this size a file becomes a head/tail preview.
  largeFileBytes: 204800,
  previewHeadLines: 80,
  previewTailLines: 40,

  // Per-layer ceilings. Unlisted layers use `default`.
  budgets: { default: "120k", byLayer: { docs: "60k" } },

  // Allow-list. Empty means "everything that is not ignored".
  include: ["src/**", "packages/*/src/**"],
  excludePatterns: ["**/*.test.ts", "fixtures/**"],

  // Your rules win over the preset's; "replace" drops the preset's rules.
  layersMode: "merge",
  layers: [{ name: "billing", match: "src/features/billing/**" }],
  kinds: [{ kind: "route", match: "src/app/api/**" }],

  // Credential handling.
  includeSensitiveFiles: false,
  secrets: {
    customPatterns: [{ rule: "internal", pattern: /CORP-[A-Z0-9]{32}/ }],
    disableDefaultPatterns: false,
  },

  // Turn individual artifacts off.
  artifacts: { readme: true, manifest: true, parts: true, navigation: true,
               projectTree: true, audit: true, monolith: false },
  includeMonolith: false,
  maxMonolithBytes: null,

  // Runs once after a successful generate; a throw becomes a manifest warning.
  hooks: { afterGenerate: (manifest) => { /* write your own artifact */ } },
};
```

## Precedence

**Command line > config file > preset > built-in default.** An explicit `--max-part-bytes` becomes
`budgets.default` and caps every `budgets.byLayer`, so the budget printed on the banner is the
budget enforced. There are no silent losses: if a value cannot be applied, the run fails.

## Wrong types are errors

`excludePatterns: "src/**"` (a string, not an array) and `previewHeadLines: 0` are rejected with
the setting, the expected shape and what arrived. So is a config that exports a Promise, an array
or a primitive.

## Layer and kind rules

```js
layers: [{ name: "api", match: "src/api/**" }]   // `layer` is accepted as an alias of `name`
kinds:  [{ kind: "route", match: "src/app/api/**" }]
```

`match` may be a glob string, a RegExp or a function. A malformed rule is an error naming the
index — for example `layers[0] is missing \`name\` (received keys: type)`.

## Secrets

29 built-in rules run on every file that enters the snapshot. Custom rules add to them:

```js
secrets: {
  customPatterns: [
    /CORP-[A-Z0-9]{32}/,                                   // bare RegExp works
    "AKIA[0-9A-Z]{16}",                                    // bare string works
    { rule: "internal", pattern: /CORP-[A-Z0-9]{32}/ },    // or name it
  ],
}
```

Masking replaces only the matched span: `dbPassword: "[REDACTED…]"` keeps the key and the line.
A file whose **path** matches a rule is skipped as `sensitive-path` with the path masked in every
artifact.

Known limits, stated plainly: a secret split across two string literals is not caught, and an
unquoted value that parses like an expression (`opts.db.password`) is treated as code. Quote the
value, or do not rely on a clean audit as a guarantee.

## Watching

```bash
npx @ankurhalder/codebase-snapshot@latest generate --watch
```

Re-generates on change, reloading the config each time; a broken config reports an error instead
of regenerating with stale settings, and VCS metadata is ignored so it does not loop.
