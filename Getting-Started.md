# Getting Started

Five minutes from nothing to a snapshot you can paste into a model.

## 1. Generate

```bash
npx @ankurhalder/codebase-snapshot@latest generate
```

```
📸 Generating snapshot for: /your/project
   Branch: main | Part budget: 300 KB

✅ Snapshot generated in 0.42s:
   - Tracked files: 118
   - Total lines:   14,203
   - Total size:    1.87 MB
   - Parts written: 6 under snapshot/parts/
   - Reports:       snapshot/reports/ (project-tree, navigation, audit)
   - Manifest:      snapshot/manifest.json
   - Fingerprint:   9f2c…(64 hex)
   - Integrity:     passed
```

No config needed. Detection picks a preset from what is in the directory (Next.js, Django, Go,
Rust, a monorepo, …) and its layers, ignores and recommended budget.

## 2. Read the output in this order

1. **`snapshot/parts/part-001.md`** — the code, grouped by layer, each file tagged with its layer,
   kind, language, size, hash and a short structural summary.
2. **`snapshot/manifest.json`** — the index: what was included, what was skipped and why.
3. **`snapshot/reports/audit.md`** — credentials redacted, files skipped, large files previewed.
4. **`snapshot/reports/navigation.md`** — which part holds which module, and what imports what.

## 3. Check that it is still true

```bash
npx @ankurhalder/codebase-snapshot@latest validate
# ✅ Snapshot is valid and up to date with disk.   exit 0
```

Edit a file and run it again: exit 1, with the drifted paths listed. That exit code is the whole
point — a pipeline can gate on it, and an agent can trust the snapshot it was handed.

## 4. Fit it to your context window

```bash
npx @ankurhalder/codebase-snapshot@latest generate --max-part-bytes 120k
```

`120k`, `120 kb`, `120000` and `1.5mb` are all accepted; the minimum is 4096. Each part is capped
at that size, and a file too large to fit gets a head/tail preview whose part header states how
many lines were omitted.

## 5. Ask it why

```bash
npx @ankurhalder/codebase-snapshot@latest explain src/payments/charge.ts
```

```
src/payments/charge.ts
  included   yes
  layer      domain   (rule src/payments/**)
  kind       logic
  language   typescript
  part       part-003.md
  secrets    none
```

`explain` always exits 0 when it can answer; the verdict is `included`. Ask it about a file it
skipped and it tells you the reason — excluded glob, gitignore, binary, sensitive file, symlink.

## 6. Make it a habit

```bash
npx @ankurhalder/codebase-snapshot@latest init --yes
```

You get a commented config listing every setting at its current value, `snapshot` and
`snapshot:validate` scripts, and the output directory in `.gitignore`. Delete any line you do not
want to change — the defaults are real.

## Where to go next

- Tune what is included and how big parts are: **[Configuration](Configuration)**
- Understand every field in `manifest.json`: **[Output](Output)**
- Wire it into an agent: **[AI Agents](AI-Agents)**
