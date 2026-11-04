# Troubleshooting

Every message is quoted exactly. If the tool is failing for a reason not listed here, open an issue
with the command, the version from `--version`, and whether the output directory already existed.

## Generation refuses to run

```
❌ Failed to generate snapshot: Refusing to replace outDir <path>: it holds no .codebase-snapshot marker (found app.ts).
   Remove the directory yourself, or point outDir at a new or empty directory.
```

- **Wrong `--out-dir`.** The default is `snapshot`; pointing it at `src` or an existing folder of
  your own is refused, because deleting it would destroy work the tool never wrote.
- **A snapshot from 3.x.** Those markers predate the evidence format, so they carry no run id.
  Delete `snapshot/` once, or point `--out-dir` somewhere new.
- **A file you added by hand inside `snapshot/`.** The message names the entries that are not part
  of the recorded inventory. Remove them, or generate somewhere else.

Related variants: `its .codebase-snapshot marker is empty`, `… carries no snapshot id`,
`… is not a snapshot this generator wrote`.

### `This directory is a git repository, but git could not list its files`

```
❌ Failed to generate snapshot: This directory is a git repository, but git could not list its files.
   A fallback scan would see a different set of files …
```

An empty or half-cloned `.git`, a OneDrive-synced checkout whose `.git` is dehydrated, a
`safe.directory` refusal or a corrupt index all produce this. The tool refuses rather than silently
scanning something different, and the message names the escape hatch:

```bash
codebase-snapshot generate --discovery walk
```

`walk` scans the tree directly and reads `.gitignore` files itself. It is honest about what it cannot
know: git's info/exclude, your global excludes file, and the fact that a tracked file whose name
matches a `.gitignore` pattern is still part of the repository. Repair `.git` instead when you can.

## The config could not be read

```
❌ The config file could not be read. Fix it, or delete it to use the defaults.
```

The tool will not run on a silent fallback to defaults: a config that exists but cannot be parsed
would ignore every setting you wrote while still reporting success. Fix the syntax, or delete the
file. `--no-config` ignores it deliberately.

Common causes: a `.cjs` file containing `export default` (it must use `module.exports`), a
`export default Promise.resolve({…})`, a setting with the wrong type (`excludePatterns: "src/**"`
instead of an array), or a layer rule missing its name.

## Budget errors

```
❌ maxPartBytes must be at least 4096 bytes (received 1000).
❌ --max-part-bytes must be at least 4096, received "1000".
❌ --max-part-bytes expects a byte count such as 120000 or "120k", received "abc".
```

Config-file forms exit 1; flag forms exit 2. A part is only useful if it fits a model, so the floor
is 4 KB.

## A part is smaller than I expected

That is the budget doing its job. A single file larger than `--max-part-bytes` cannot be split
across parts, so it is emitted as a preview up to the budget and the header states how many lines
were omitted. Raise the budget, or raise `largeFileBytes` if you want full bodies of large files.

## `validate` exits 1

```
❌ Snapshot validation failed:
  - modified: src/app.ts
  - deleted: src/old.ts
  - new file: src/new.ts
  - config: maxPartBytes: manifest 307200 vs current 122880
```

The snapshot no longer matches disk or the current config. Re-run `generate`. A config mismatch
means the snapshot was produced with different settings — pass the same flags you generated with,
or update the config.

## `validate` says a part is missing

Usually a partially deleted snapshot, or two runs fighting over one output directory. Regenerate.
If it repeats, check for a watcher and a manual run targeting the same `--out-dir`.

## `report` exits 1

`report` only fails when it cannot read the snapshot:

- `Manifest not found at … Run generate first.`
- `… is not a snapshot manifest: missing \`counts\`` — wrong `--out-dir`, or a foreign file named
  `manifest.json`.

It does not check drift; that is `validate`.

## `--watch` does not loop

It re-generates on change, reloads the config each run, and ignores `.git`, `.hg`, `.svn` and
`.bzr` plus its own output and staging directories. A broken config produces an error instead of
regenerating with stale settings.

## Flags are rejected

```
❌ --watch does not apply to `validate` and was not applied. It is accepted by: `generate`.
```

A flag that had no effect used to be accepted silently. Now it is a usage error, and the message
lists the commands that do accept it.

## Nothing prints and the exit code is 0

Almost always a stale global install shadowing the registry copy:

```bash
npm ls -g --depth=0 | grep codebase-snapshot
npm rm -g @ankurhalder/codebase-snapshot
```

Then re-run with `npx @ankurhalder/codebase-snapshot@latest`.

## A secret is missing from the snapshot

Sensitive files are skipped by design: ask `explain .env` and you will see `sensitive-file`. If you
genuinely want them included, pass `--include-sensitive-files` — the values are still redacted.

## Something changed in the output that I did not change

`--watch` and manual runs targeting the same directory share a staging lock, so the second run
refuses rather than half-writing. Check for one of those, and for a hook in your config that writes
files after generation.
