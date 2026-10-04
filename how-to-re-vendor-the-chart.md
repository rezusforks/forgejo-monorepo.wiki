**Task:** pull a new upstream `forgejo-helm` chart into `charts/forgejo-monorepo` while preserving the Rezuscloud patches, contracts and release line.

The chart is a **single directory** — `charts/forgejo-monorepo/` — holding the vendored upstream tree *and* the contract files at its root (`UPSTREAM_CHART` pin, `PATCHES.yaml` delta declaration, `REZUSCLOUD.md`, `values-rc-testing.yaml`).

## The native way (no repo scripts)

```console
gh workflow run vendor-bump.yml -f component=chart -f version=17.1.5
```

The [vendor-bump workflow](https://github.com/rezuscloud/forgejo-monorepo/actions/workflows/vendor-bump.yml) pulls the upstream chart, restores the preserve-list, re-applies the declared patches, carries the local chart version/appVersion across the swap, updates the pin, lints, and opens a PR.

## What the workflow guarantees

| Artifact | Fate |
|----------|------|
| `charts/forgejo-monorepo/` (Chart.yaml, templates/, docs/, …) | upstream forgejo-helm, refreshed |
| `PATCHES.yaml`, `UPSTREAM_CHART`, `REZUSCLOUD.md`, `values-rc-testing.yaml` | preserved untouched |
| `charts/` (dependency tarballs) | restored across the swap |
| local chart `version` / `appVersion` | preserved (chart N+2 → app N, set at release time) |

## Verify the PR

- The vendored-guards **chart** job runs on the PR and must be green: every difference vs the pinned upstream declared in `PATCHES.yaml`, signatures present, `helm lint` + `helm template` render.
- `git diff charts/forgejo-monorepo/Chart.yaml` — expect only the upstream-delta; our identity (name `forgejo-monorepo`, home/sources, versions) intact.

## After merge

The result ships on the next release ([[how-to-cut-a-release]]) — `release.yml` packages `charts/forgejo-monorepo` and derives the chart version from the tag (chart = app + 2, upstream forgejo-helm convention).

## Don'ts

- **Don't hand-edit the vendored tree** to add Rezuscloud behavior — that's values territory; a hand-edit makes the guard RED until declared in `PATCHES.yaml` or reverted.
- **Don't bump the local chart version here** — it follows the release tag.
