# codebase-snapshot

**Turn a repository into a snapshot an LLM can actually read.**

`codebase-snapshot` walks a codebase, reads every file through the TypeScript compiler and a set
of language profiles, redacts credentials, and writes a partitioned Markdown snapshot plus a
machine-readable index — sized to a token budget you choose, instead of hoping `cat **/*` fits.

```bash
npx @ankurhalder/codebase-snapshot@latest generate
```

That writes `./snapshot/`: parts sized for a context window, a `manifest.json` index, an audit of
what was redacted and what was skipped, a navigation map and a project tree.

---

## Start here

| If you want to… | Read |
| :--- | :--- |
| Install it, or run it without installing | **[Installation](Installation)** |
| Get a first snapshot and understand the output | **[Getting Started](Getting-Started)** |
| Point an AI agent at it | **[AI Agents](AI-Agents)** |
| Tune sizes, inclusions and secrets | **[Configuration](Configuration)** |
| Know what every file in `snapshot/` means | **[Output](Output)** |
| Look up a command or flag | **[CLI Reference](CLI-Reference)** |
| Fix something that is failing | **[Troubleshooting](Troubleshooting)** |
| Check a claim or a limitation | **[FAQ](FAQ)** |

## What it actually does

- **Partitions by budget.** `--max-part-bytes 120k` means no part exceeds 120 KB. Files larger
  than `largeFileBytes` get a head/tail preview with the omitted line count stated in the part.
- **Indexes instead of guessing.** `manifest.json` records every included file with its layer,
  kind, language, hash and part, and every skipped file with a reason. `validate` re-reads the
  repository and exits non-zero on drift, so a pipeline can gate on the context being fresh.
- **Redacts before writing.** 29 built-in rules cover AWS, Stripe, Slack, GitHub, Google, Twilio,
  Vault, Docker Hub, HuggingFace and friends, plus assignments by credential-shaped key name,
  `Authorization` headers and credentials embedded in URLs. Masking replaces only the matched
  value, so the surrounding line survives.
- **Refuses to guess.** An unknown preset, an unparseable config, an invalid budget and a flag
  that does not apply to the command are all hard errors. The tool never silently falls back.
- **Never deletes what it did not write.** The output directory is replaceable only when
  `.codebase-snapshot` proves this tool wrote it and the directory holds nothing else.
- **Tells you what it could not do.** Every excluded path carries one of eleven reasons; a UTF-16
  file is transcoded rather than dropped, a file that is not valid UTF-8 is labelled
  `utf-8-lossy`, and `manifest.files[]` states the bytes it actually emitted. When `.git` exists but
  cannot be listed, the run refuses and `--discovery walk` is the documented escape hatch.
- **Answers in JSON even when it fails.** `--format json` writes one parseable document on every
  outcome — the payload on success, `{"error":{"message","exitCode"}}` on failure.

## The three commands that matter

```bash
npx @ankurhalder/codebase-snapshot@latest init --yes   # optional: write a commented config
npx @ankurhalder/codebase-snapshot@latest generate     # write ./snapshot/
npx @ankurhalder/codebase-snapshot@latest validate     # exit 0 = still true, 1 = drift
```

Everything else — `report`, `explain`, `diff`, `describe`, `skill` — answers a question without
you reading the whole snapshot.

## Requirements

Node.js **18 or newer**. One runtime dependency (`typescript`, used for AST analysis). No daemon,
no service, no database.

## Links

- [npm](https://www.npmjs.com/package/@ankurhalder/codebase-snapshot) ·
  [GitHub](https://github.com/ankurhalder/codebase-snapshot) ·
  [Changelog](https://github.com/ankurhalder/codebase-snapshot/blob/main/CHANGELOG.md) ·
  [Security policy](https://github.com/ankurhalder/codebase-snapshot/blob/main/SECURITY.md)
