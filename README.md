# fleet-mdm-assets

Packages that Cockroach Labs' [Fleet](https://fleetdm.com) server downloads and installs on company Macs.

**This repository is public on purpose.** Fleet's server fetches package URLs without logging in, so the files must be
reachable anonymously. For that reason it holds **only non-sensitive items**:

| File | What | Notes |
|---|---|---|
| `packages/CockroachLabsWallpapers-6.2026.pkg` | Six Cockroach Labs desktop wallpapers | Brand artwork. Installs to `/Library/Desktop Pictures`. |
| `packages/Geist-Fonts-1.0.pkg` | The Geist typeface (18 TrueType files) | Geist is open source under the SIL Open Font License 1.1. |

**Never add** secrets, tokens, internal tools, vendor-licensed installers (TraceForce, Netskope, CrowdStrike…), or anything that is
not fine for the whole internet to read.

## How it is used
The Fleet GitOps repo (`cockroachlabs/fleet-mdm-poc-corpeng`) references each file by a **commit-pinned URL** and its
**SHA-256**, so a package cannot change without a reviewed pull request there:

```yaml
- url: https://raw.githubusercontent.com/cockroachlabs/fleet-mdm-assets/<commit-sha>/packages/<file>.pkg
  hash_sha256: <sha-256 of the file>
```

To update a package: open a PR here, merge it, then point the GitOps repo at the new commit and hash.

Owners: CorpEng (@krishnacrl, @cdog2020).
