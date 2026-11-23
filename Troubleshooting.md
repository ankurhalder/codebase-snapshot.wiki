# Troubleshooting

## `A configuration already exists`

`init --yes` keeps an existing config. Use `--force` to replace it. If the file is CommonJS
`.js` or `.cjs`, the wizard refuses: it writes JSON/ESM, and a new file beside the old one
would silently shadow it. Delete or rename the old file first.

## `A first run exits 2 with no terminal`

The bare command asks one question before writing a config. In CI there is no terminal, so it
refuses to guess. Name the command:

    npx -y codebase-snapshot@0.20.12 init --yes
    npx -y codebase-snapshot@0.20.12 generate

or use `--autopilot` / `setup`.

## `Refusing to replace outDir`

The output directory contains files this tool did not write, or a marker whose inventory does
not match. Point `outDir` at a new directory, or remove the foreign files yourself. The tool
will not erase user data to make a run succeed.

## `Another generate run is already using the staging directory`

Two runs share a `tmpDir` or `outDir`. Wait for the first to finish. A lock older than 120 s
with a dead pid is reclaimed automatically; a malformed or empty lock is reclaimed after 5 s.
The message names the lock file if you need to inspect it.

## `Snapshot validation failed: file(s) have been modified`

The tree changed after generate. Regenerate. If you intentionally changed only a config
budget, regenerate as well: the config digest is part of the manifest.

## `There is no snapshot manifest`

The MCP server is pointing at a directory with no `snapshot/manifest.json`. Run `generate
--cwd` at the repository root, or pass the same `outDir` you generated into.

## `executable config ... this server does not run repository code`

MCP and `serve` refuse `.ts`/`.js`/`.mjs` configs. Move the settings to `snapshot.config.json`,
or run the CLI, which is allowed to execute the repository's own config.

## A secret still appears in the snapshot

Check whether the file is in `files[]` and whether the value is a literal. Redaction masks
matched spans; a value split across many lines or encoded in a custom format may not match.
Use `secrets.customPatterns` for an internal format and re-run `health`. Never paste the real
value into an issue.

## `npx` runs an old build

A local dependency or a global install can shadow `npx`. Print the version and the executable:

    npx codebase-snapshot --version
    npm ls codebase-snapshot

Pin the exact version, or remove the stale global copy.

## `update` exits 2

The registry is unreachable (offline, proxy, DNS). The update check is optional; `generate`
and `validate` work without it. Use `--no-update-check` in a closed environment.
