# How-to — cut a release

**Task:** produce stable, versioned artifacts (image + `fj` binary + chart). Read [[reference-versioning]]
first — the grammar and channel model live there; this page is the procedure.

## TL;DR — you usually don't

The dev channel is continuous: every green merge to the release branch publishes `X.Y.Z-dev.NNNNNN`.
A stable release is a deliberate act, cut when you want a pinned, addressable artifact. The daily sync
**never** mints a version.

## Cut a stable release

1. **Decide the ordinal.** Identity comes from the upstream version on the line (`X.Y.Z` — the highest
   `vX.Y.Z` tag upstream, discovered at build time); you only choose `N` in `-rezus.N`. Continue the
   existing sequence (`git tag -l 'v*-rezus.*'`).

2. **Cut the tag on the release branch head:**

```console
git tag vX.Y.Z-rezus.N            # tag = trigger, not identity
git push origin vX.Y.Z-rezus.N
```

3. **`release.yml` fires on the tag** (`v*-rezus.*`) and derives everything:

| Artifact | Value |
|---|---|
| server image | `ghcr.io/rezuscloud/forgejo:X.Y.Z-rezus.N` (+ fingerprint `…-<shortsha>`) |
| `VERSION` | `X.Y.Z+rezus.N` (provenance is semver build metadata) |
| chart | `oci://ghcr.io/rezuscloud/charts/forgejo-monorepo:<chart-version>` (chart = app + 2, upstream forgejo-helm convention) |
| `fj` binary | built from `./cmd/fj`, attached to the release |

4. **Verify:**

```console
gh run watch                       # the release run
gh release view vX.Y.Z-rezus.N
```

There is no version file to edit anywhere — `distributions/` is intentionally empty (its history is the
cautionary tale; [[reference-versioning]]).

## Notes for channel consumers

- Consumers tracking the dev channel match on the release-line prefix (`X.Y.Z-dev.NNNNNN`); that prefix moves
  only in the coordinated major transition ([[how-to-keep-the-fork-updated]], add-a-row). Pinning to a stable
  tag instead is always available — see [[how-to-test-a-build]] for chart consumption patterns.
- Any `X.Y.Z-dev-<sha8>` tag is addressable, so mid-channel pinning/rollback needs no release.

## Hard rules

- **Never hand-edit a version anywhere.** Tags in, artifacts out; everything between is derived.
- **Never tag to "re-run" a release** — re-run the workflow (`gh run rerun`) or dispatch `release.yml` with
  the version input; the same tag must always mean the same artifacts.
