# Remote Repositories

`generate --remote` clones a repository and records where it came from. The clone is shallow,
single-branch, without submodules, tags or LFS.

    npx codebase-snapshot@0.20.12 generate --remote https://github.com/owner/repo
    npx codebase-snapshot@0.20.12 generate --remote https://github.com/owner/repo --ref v2.1.0

The manifest's `source` records URL, host, owner, repo, ref and the fetched commit, so the
artifact is traceable. The run sets `--no-config`: a fetched repository's executable config is
not run and its outDir/tmpDir are not trusted.

## URL rules

- HTTPS only. `http:` is refused.
- No credentials in the URL; use `GITHUB_TOKEN` or `GH_TOKEN`.
- The host must resolve to public addresses. Loopback, RFC1918, link-local, CGNAT, multicast,
  IPv4-mapped IPv6 and NAT64/6to4 forms are refused.
- IPv6 literals are accepted, including `[::1]` with `--allow-private` and public literals.
- A GitHub token is sent only to `github.com` or a host listed in
  `CODEBASE_SNAPSHOT_GITHUB_HOSTS`.

`--allow-private` is the deliberate override for private addresses and `file:` URLs. It is for
tests and air-gapped mirrors, not a general bypass.

## Local / air-gapped

    npx codebase-snapshot@0.20.12 generate --remote file:///srv/git/repo --allow-private

`file:` requires `--allow-private`. The same SSRF and token rules apply to `https:`; `file:`
is a local path, not a network fetch.

## Cleanup

The CLI removes the temporary clone when the run ends. `serve` keeps clones alive for the
page's later reads and removes them on shutdown. A hard kill (`SIGKILL`) can leave a
`codebase-snapshot-clone-*` directory in the system temp directory; that is an OS limitation.

## Provenance

    "source": {
      "url": "https://github.com/owner/repo",
      "host": "github.com",
      "owner": "owner",
      "repo": "repo",
      "ref": null,
      "commit": "a1b2c3...",
      "fetchedAt": "..."
    }

A snapshot of a remote repository is still a snapshot of a moment. `validate` checks the
cloned tree, not the upstream branch.
