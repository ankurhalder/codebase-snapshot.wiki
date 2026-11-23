# Validation and Health

`validate` answers "is this snapshot still current?" `health` answers "is this snapshot
honest and safe to share?" They are different questions.

## validate

    codebase-snapshot validate
    codebase-snapshot validate --format json

It checks:

- the manifest shape and path confinement;
- the config digest (budgets, flags, includes/excludes, artifact selection);
- every included file's hash against disk;
- every recorded artifact's hash and size;
- `incomplete[]` against `files[]`;
- the Ed25519 signature, when `signature.json` exists.

Exit `0` current; `1` drift or malformed. `--skip-artifacts parts` accepts a navigation link
to a part the run deliberately did not write; that is expected absence, not drift.

Pass the same generation-only flags (`--include-diffs`, `--include-logs`, `--token-tree`,
`--skeleton`, include/exclude) that produced the snapshot, or validation reports a selection
mismatch.

## health

    codebase-snapshot health
    codebase-snapshot health --deep --format json
    codebase-snapshot health --strict

The audit covers: manifest and part presence/hashes, artifact inventory, body bytes and
lines, markdown section structure, skip accounting, token fit against 32k/128k/200k, freshness
against HEAD, signature presence/validity, unmasked secrets, values from excluded sensitive
files, host paths, and summary claims. `--deep` replays every full body against the source.

Exit `0` with no critical failure. A warning is exit `0` unless `--strict` is passed; a
critical failure is exit `2`. The JSON form includes each check's `id`, `severity`, `status`,
`detail` and the score. The score is a summary, not a substitute for reading failed checks.

A common non-security warning is `pii.paths` on documentation examples such as `/Users/you`.
That is a host-path-looking string, not a credential. Redact or rephrase the example if a
strict gate must be green.

## Signing

    SNAPSHOT_SIGNING_KEY="$(cat key.pem)" codebase-snapshot generate --sign
    codebase-snapshot validate

The signature is Ed25519 over `manifest.json`; `signature.json` writes the public key, the
manifest digest, the fingerprint and the signature. `keyOrigin` is `configured` or `ephemeral`.
A snapshot without `signature.json` is valid but health's signature check is a skip.

## Workspace health

`health --all-members` audits every snapshot a `--workspace` run wrote. It reads
`WORKSPACE.json` through the confined reader, refuses symlinked members/index, and reports one
record per member. See [Workspaces](Workspaces).
