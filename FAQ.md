# FAQ

## Is this a replacement for reading the code?

No. It is a way to hand a model the *right* 120 KB instead of the wrong 2 MB: a budgeted,
indexed, redacted view of the repository, with a manifest the model can navigate and a validator
that tells you when it went stale.

## How big is a snapshot?

Roughly the size of the included source plus the per-file headers. A 1.87 MB repository produced
six parts under a 300 KB budget. You control the ceiling with `--max-part-bytes`; `report` prints
the real numbers.

## Why do some files appear as previews?

Two different reasons, and the manifest distinguishes them:

- `isLarge: true` — the file exceeds `largeFileBytes`, so you get head and tail with the omitted
  line count.
- `isPreviewTruncated: true` — the file exceeded the part budget even though it is not "large".

Both are `inclusionMode: "preview"`. Raise the budget or `largeFileBytes` to get full bodies.

## Does it read my `.env`?

No. Credential-bearing files (`.env`, `*.pem`, `.npmrc`, `id_rsa`, `.ssh/`, …) are skipped with
reason `sensitive-file`, and they are listed in `skipped[]` so you can see the decision.
`--include-sensitive-files` opts in, and values are still redacted.

## How reliable is the redaction?

It is pattern-based: 29 built-in rules plus any you add, and masking replaces only the matched span
so surrounding code survives. It is a strong first line, **not a guarantee**. Known gaps, stated
in [SECURITY.md](https://github.com/ankurhalder/codebase-snapshot/blob/main/SECURITY.md): a secret
split across two string literals, a backslash continuation, a template-literal concatenation, and
an unquoted value that parses like an expression. Treat a clean audit as evidence the known
patterns did not fire.

## What happens if I run it in a repository I do not trust?

A `.json` config is inert, but a `.ts` / `.js` / `.mjs` / `.cjs` config is **imported and
executed** — it has to be, to express a RegExp or a hook. Run with `--no-config` in a checkout you
do not trust, which loads nothing at all.

## Will it delete my files?

Only the snapshot directory, and only when `.codebase-snapshot` proves this tool wrote it *and*
every entry in the directory is in the recorded inventory. Anything else is refused with the
offending entries named. Concurrent runs take a lock and a unique staging directory, so a losing
run exits cleanly instead of half-writing a snapshot.

## Can two runs share a repository?

Yes, if they use different `tmpDir` values in the config — a run takes a lock on both `outDir`
and `tmpDir`, so two runs sharing either one serialise. Two runs with different `--out-dir`s but
the same staging directory serialise: one succeeds, the other refuses before touching anything.

## Does it work offline?

Yes, once installed. `npx` needs the registry the first time; after that the package is cached.

## Which languages get real structure?

TypeScript and JavaScript are parsed with the TypeScript compiler (`summaryQuality: "ast"`). Go,
Rust, Python, Java, C#, PHP and Ruby get structural summaries; JSON and Markdown get shape
summaries; anything shapeless (`.txt`, `.gitignore`) gets none, and `summaryQuality` is absent
rather than invented.

## Does it respect `.gitignore`?

Yes, in git and non-git scans alike, and an ignored path is recorded in `skipped[]` — nothing is
dropped silently.

## Can I use it in CI?

Yes, and that is the intended pattern:

```bash
npx @ankurhalder/codebase-snapshot@latest generate
git diff --exit-code snapshot/     # context is a build artifact
```

or keep the snapshot out of git and gate on `validate` after generation.

## Why is there no `snap` binary any more?

There is. 3.0.0 removed it by mistake; 4.0.0 restored it. Both names point at the same executable.

## Custom `tmpDir` name — anything to know?

If you point `tmpDir` at a directory name that is not on the built-in ignore list, a *different*
run scanning the same repository could pick up that staging directory while it is in use. Prefer
the default, or keep the staging directory inside a path the scanner ignores.
