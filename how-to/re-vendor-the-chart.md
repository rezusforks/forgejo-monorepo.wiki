# How-to — re-vendor the chart

**Task:** pull a new upstream `forgejo-helm` chart into `charts/forgejo` while preserving the Rezuscloud
differences. The vendored chart must stay a **drop-in** — structurally identical to upstream, differing only
in default image repository, `Chart.appVersion`, and chart version.

## What's ours vs upstream in `charts/`

| Path | Owner | Survives re-vendor? |
|---|---|---|
| `charts/forgejo/` (Chart.yaml, templates/, docs/, …) | upstream forgejo-helm, vendored | refreshed from upstream |
| default image repo + appVersion + chart version | our deltas | **re-applied by the script** |
| `charts/forgejo.rezuscloud/` (REZUSCLOUD.md, values-rc-testing.yaml) | ours | **preserved, untouched** |

Resuscloud *values* never live in the vendored chart — they live in the overlay or in GitOps
(`k8s-config/apps/forgejo/`). That separation is what makes re-vendoring mechanical.

## Procedure

```console
git switch -c rz/chart-revendor-<upstream-version> origin/rezus/forgejo-16
bash hack/sync-forgejo-chart.sh          # re-pulls upstream chart, re-applies our deltas
```

Then review what actually changed:

```console
git diff --stat
git diff charts/forgejo/Chart.yaml       # version/appVersion bumps + our defaults intact
```

Check the invariants:

- `Chart.yaml`: version follows the **N+2 convention** (chart `18.x` ships app `16.x` — see
  [[reference/versioning]]), `appVersion` matches the Forgejo build line, image repository is
  `ghcr.io/rezuscloud/forgejo`
- our three deltas (image repo, appVersion, chart version) present; everything else byte-equal to upstream
  modulo the new upstream version
- `charts/forgejo.rezuscloud/` untouched by the diff

Commit (`RZ/chart: re-vendor forgejo-helm <upstream-version>`), PR against `rezus/forgejo-16`. The chart ships
on the next release ([[how-to/cut-a-release]]) — the release workflow packages `charts/forgejo` and derives
its version from the tag.

## If upstream changed a template we care about

Template changes arrive as normal vendored diffs — review them like any upstream change (breaking value
renames surface here). Deployment-affecting changes need a matching GitOps values check before the release
that carries them rolls out.

## What NOT to do

- **Don't hand-edit `charts/forgejo/`** to add Rezuscloud behavior — that's overlay/values territory; a
  hand-edited vendored file silently rots until the next re-vendor drops it.
- **Don't bump the chart version by hand** — it's derived at release time from the tag; the vendored
  `Chart.yaml` carries the *default* only.
