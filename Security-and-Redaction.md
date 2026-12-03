# Security and Redaction

The threat model is a local process reading untrusted repository content and optional URLs.
The controls below are enforced in code; the residual risks are listed honestly.

## Sensitive files

`.env`, `*.pem`, `id_rsa`, `.npmrc`, cloud credential files, backup spellings and other
credential-bearing names are excluded by default. They appear in `skipped[]` with reason
`sensitive-file`. `includeSensitiveFiles: true` opts in for the CLI; MCP and `serve` refuse
it.

## Redaction

Values are masked in place; the key and surrounding syntax stay readable. A matched line is
never copied into an artifact, report or SARIF output. The scanner covers:

- assignments, quoted and unquoted, long values with no length cliff;
- PEM private-key blocks, including unterminated blocks and comment prefixes;
- Dockerfile/Containerfile `ENV`/`ARG`, including line continuations, space-form values and
  `${VAR:-fallback}` / `${PREFIX}literal`;
- YAML/JSON block scalars, values on the next line, key-line comments, `|2-`/`>2+` headers,
  quoted-key scalars, YAML lists and JSON arrays;
- concatenated literals and credentials beside an existing marker;
- secrets in paths, summaries, diffs, logs, briefs and hook errors. Diff hunks are redacted
  against both the old and new full files, so a partial -U3 PEM or block-scalar hunk cannot leak.

A placeholder (`replace-me-...`, `<...>`) and a variable reference (`$TOKEN`) are not
literal secrets and stay readable. The audit re-scans the emitted text and is idempotent.

## Health

`health` recomputes what the manifest claims: part/artifact hashes, body bytes and lines,
per-section structure, skip accounting, token fit, freshness, and unmasked secrets. It also
compares values from excluded sensitive files against the artifacts. `--deep` replays every
full body against the source; when nothing can be replayed it reports `skip`, not `pass`.
`health --no-config` audits a checkout without loading its executable config.

Part reads through MCP verify the recorded SHA-256 and byte size. A missing or tampered part
falls back to the working tree and marks the answer `partial`; it is never served as current.

## Hidden instructions and receipts

Context, read and locate responses remove HTML comments that look like AI instructions,
zero-width characters and bidi controls before returning text. The `security` array names the
kind and line without echoing the payload; a multi-line comment is replaced with a marker while
preserving line numbers. Context responses also carry a deterministic receipt: each chunk has a
SHA-256, and a canonical digest covers chunks, omissions, security findings and trust. With
`SNAPSHOT_SIGNING_KEY` configured, `signReceipt: true` adds an Ed25519 signature over that
payload. A receipt proves what was returned; it does not prove the code was correct.

`--strict` promotes warnings to a non-zero exit. The repository's own warning is the host-path
check finding documentation examples such as `/Users/you`; that is not a credential.

## Ownership and replacement

The output directory is replaceable only when `.codebase-snapshot` records a complete run and
the inventory matches every file. The marker is evidence, not a signature: a writer with
permission on the directory can forge it. It protects against accidents, not a malicious
local writer.

## Executable configuration

The CLI runs a repository's `.ts`/`.js`/`.mjs` config because the user invoked the repository's
own command. MCP and `serve` refuse it, a remote clone's config is never executed, and the
Change Guard hook refuses it too because the hook runs automatically on every edit.

## Residual risks

- **TOCTOU.** A confined read validates with lstat/realpath and then opens by path; a
  concurrent writer can swap between the check and the open.
- **Lock reclamation race.** A stale-lock reclaim re-stats before unlink; the window is narrow
  but not zero.
- **DNS rebinding.** `--remote` resolves once before `git clone`, which resolves again.
- **Signing key environment.** `SNAPSHOT_SIGNING_KEY` is visible to hooks and child processes.
- **SSE query tokens.** Legacy `/sse` and `/messages` accept `?token=`; query strings can reach
  proxy logs and browser history.
- **Pattern limits.** Obfuscated secrets and prompt injection are not solved by redaction.

Report a vulnerability privately; see `SECURITY.md` in the repository. Do not paste real
credentials into an issue.
