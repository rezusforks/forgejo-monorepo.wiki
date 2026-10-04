# How-to — test a build

**Task:** try out an image, chart version, or value — a build from this repository — in an environment you
control, without waiting for a release cycle.

## What you need

- the chart: `oci://ghcr.io/rezuscloud/charts/forgejo-monorepo` (drop-in for upstream `forgejo-helm` — every upstream
  value works unchanged)
- a target image, from either channel ([[reference-versioning]]):
  - **dev channel** (continuous): `X.Y.Z-dev.NNNNNN` (immutable), `X.Y.Z-dev-<sha8>` (addressable),
    `dev-<major>` / `dev` (mutable)
  - **stable**: `X.Y.Z-rezus.N`
- persistence + a hostname you control

## Pattern 1 — test a whole chart release (recommended)

```console
helm install forgejo-test \
  oci://ghcr.io/rezuscloud/charts/forgejo --version <chart-version> \
  -n forgejo-test --create-namespace \
  -f charts/forgejo-monorepo/values-rc-testing.yaml
```

`values-rc-testing.yaml` (in the repo) is the maintained non-production overlay: single replica, distinct
`ROOT_URL`, relaxed logging. Point it at your hostname:

```console
helm upgrade forgejo-test oci://ghcr.io/rezuscloud/charts/forgejo --version <chart-version> \
  -n forgejo-test -f values-rc-testing.yaml \
  --set gitea.config.server.ROOT_URL=https://forgejo-test.example.com/
```

## Pattern 2 — pin one image against any chart

To test a specific build without changing the chart, override `image.tag`. Remember the chart appends
`-rootless` when `image.rootless: true`:

```yaml
image:
  rootless: true
  tag: "X.Y.Z-dev-<sha8>-rootless"      # tag already carries the suffix…
  # or: rootless: false + tag: "X.Y.Z-dev-<sha8>"
```

## Testing an unmerged build

The dev channel only builds release-branch heads. For an open PR, build locally:

```console
docker build -f Dockerfile.rootless -t forgejo:pr-test .
# run with Pattern 2 against any chart version
```

## Notes

- **Multi-arch:** images are built `amd64+arm64` — match your test node, or let Docker pick.
- **Actions:** an instance without registered runners simply skips Actions; that registration is an
  instance/fleet concern, outside this repo.
- If you find yourself copying chart template files for a test, that's a chart change —
  [[how-to-re-vendor-the-chart]].
