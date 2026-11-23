# FAQ

**Is this a replacement for reading the code?**
No. It is a budgeted, validated context artifact. It records what it omitted and lets an agent
ask for a window, a part or a symbol instead of guessing.

**Does it send my code anywhere?**
No. The CLI is local. The only network calls are the optional update check, `--remote` (a
clone you asked for), and the registry lookup in `update`. MCP stdio makes no network request.

**What is the difference between `validate` and `health`?**
`validate` checks currentness/drift. `health` audits the artifact for lies, leaks and wasted
tokens. Run both after a release build.

**Why is the manifest's token count different from `reports/tokens.md`?**
The manifest uses the structural `estimateTokens`; the report and the budget planner use one
token per four bytes. They are deliberately different estimates, not a bug.

**Why is a file missing?**
Ask `snapshot_explain <path>` or look in `skipped[]`. The reason is one of: ignore rule,
sensitive file, binary, absent, unreadable, outside the root, tool output, or preview/budget.

**Can I include `.env`?**
The CLI can with `--include-sensitive-files`. MCP and `serve` refuse it. Prefer a dedicated
secret manager; a snapshot is meant to be shareable.

**Does it work without git?**
Yes. `--discovery walk` reads `.gitignore` files directly, including nested ones. `git` mode
requires a usable repository and refuses rather than silently falling back.

**Can two runs share an output directory?**
They serialise on `outDir`/`tmpDir` locks. A second run either waits or fails cleanly with the
lock message; it does not write into the first run's staging tree.

**Can I run it on Windows?**
Yes. The repository tests Windows path, junction, OneDrive and rename behaviour. The default
output swap handles a held directory by removing the guard-cleared copy only after checking
the marker.

**How do I upgrade?**
Read [Upgrading](Upgrading). Nothing has been removed since 0.12.14; the behaviour changes are
listed there.
