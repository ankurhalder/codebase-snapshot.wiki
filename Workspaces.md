# Workspaces

`--workspace` packs several repositories into one run, one snapshot per member, plus a
`WORKSPACE.json` index.

    npx codebase-snapshot@0.20.12 generate --workspace packages/api,packages/web
    npx codebase-snapshot@0.20.12 validate --workspace packages/api,packages/web
    npx codebase-snapshot@0.20.12 health --all-members

Each member gets its own config resolution and its own output directory. The caller's
generation flags are forwarded to every member; a member's own config is ignored for that run,
so one member cannot silently choose a different budget or artifact set.

## WORKSPACE.json

The index records each member's name, path, snapshot directory, fingerprint, file count and
whether it was written. It is the only file the workspace command adds at the root.

Members with the same basename are refused before anything is written. A missing member is
reported and makes the run exit `1` after the others are written; it does not abort the
whole run silently.

## Validate and health

`validate --workspace` compares the index with each member snapshot. `health --all-members`
audits each member and reports one JSON record per member; a member whose source directory is
gone is a warning, not a 100/100. The index is read with the same confinement as any other
snapshot file and a symlinked member is refused.

## When to use it

Use a workspace for a monorepo whose packages have genuinely different budgets or presets, or
for a set of sibling repositories you want to hand to an agent together. For one repository,
a normal generate is simpler and has one manifest.
