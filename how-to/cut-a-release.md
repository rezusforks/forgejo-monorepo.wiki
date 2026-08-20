# How-to — cut a release

**Task:** produce stable, versioned artifacts (image + `fj` binary + chart). Read [[reference/versioning]]
first — the version grammar and channel model live there; this page is the procedure.

## TL;DR — you usually don't

Prod tracks the **dev channel** continuously (Flux ImagePolicy on `16.0.2-dev.NNNNNN`). A stable release is a
deliberate act, cut when you want a pinned, addressable, versioned artifact — not part of the daily loop.
Daily sync **never** mints a version.

## Cut a stable release

1. **Decide the ordinal.** Identity comes from upstream (currently `16.0.2`); you only choose `N` in
   `-rezus.N`. Continue the existing sequence (`git tag -l 'v*-rezus.*'`).

2. **Cut the tag on the release branch head:**

```console
git tag v16.0.2-rezus.N rezus/forgejo-16   # tag = trigger, not identity
git push origin v16.0.2-rezus.N
```

3. **`release.yml` fires on the tag** (`v*-rezus.*`) and derives everything:

| Artifact | Value |
|---|---|
| server image | `ghcr.io/rezuscloud/forgejo:16.0.2-rezus.N` |
| `VERSION` | `16.0.2+rezus.N` (provenance is semver build metadata) |
| chart | `oci://ghcr.io/rezuscloud/charts/forgejo:18.0.2-rezus.N` (chart N+2 → app N) |
| fingerprint tag | `16.0.2-rezus.N-<shortsha>` |
| `fj` binary | built from `./cmd/fj`, attached to the release |

4. **Verify:**

```console
gh run watch                       # the release run
gh release view v16.0.2-rezus.N
```

There is no version file to edit anywhere — `distributions/` is intentionally empty (its history is the
cautionary tale; see [[reference/versioning]]).

## Switch production to a stable release

Prod runs the dev channel by default. To pin to a stable version, one edit in the GitOps repo:

```yaml
# k8s-config/apps/forgejo/forgejo-helm-values.yaml
image:
  fullOverride: ghcr.io/rezuscloud/forgejo:16.0.2-rezus.N   # drop the $imagepolicy annotation
```

Commit — Flux reconciles. To return to continuous dev, restore the annotated `fullOverride` (the current
digest-committed value is in git history; also see [[reference/maintenance]], deployment section).

## Release an RC / test build

Not a version cut at all — see [[how-to/deploy-a-test-instance]].

## Hard rules

- **Never hand-edit a version anywhere.** Tags in, artifacts out; everything between is derived.
- **Never tag to "re-run" a release** — re-run the workflow (`gh run rerun`) or dispatch `release.yml` with
  the version input; the same tag must always mean the same artifacts.
- **The ImagePolicy prefix is pinned to the release line** (`16.0.2`); it moves only in the coordinated
  major-transition change ([[how-to/keep-the-fork-updated]], step on major upgrade).
