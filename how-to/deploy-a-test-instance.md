# How-to — deploy a test instance

**Task:** run a Rezuscloud Forgejo build somewhere that is *not* production, to test an image, a chart version,
or a value — without touching `git.rezus.cloud`.

## What you need

- the chart: `oci://ghcr.io/rezuscloud/charts/forgejo` (drop-in for upstream `forgejo-helm` — every upstream
  value works unchanged)
- a target image to test, from either channel:
  - **dev channel** (continuous): `ghcr.io/rezuscloud/forgejo:16.0.2-dev.NNNNNN` (immutable),
    `:16.0.2-dev-<sha8>` (addressable), `:dev-16` / `:dev` (mutable)
  - **stable**: `ghcr.io/rezuscloud/forgejo:16.0.2-rezus.N`
- persistence + a hostname you control

## Pattern 1 — test a whole chart release (recommended)

```console
helm install forgejo-test \
  oci://ghcr.io/rezuscloud/charts/forgejo --version <chart-version> \
  -n forgejo-test --create-namespace \
  -f charts/forgejo.rezuscloud/values-rc-testing.yaml
```

`values-rc-testing.yaml` (in the fork repo) is the maintained non-production overlay: single replica, distinct
`ROOT_URL`, relaxed logging. Override the hostname for your instance:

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
  tag: "16.0.2-dev-1a2b3c4d-rootless"     # tag already carries the suffix…
  # or: rootless: false + tag: "16.0.2-dev-1a2b3c4d"
```

## Testing a build from an open PR

The dev channel only builds `rezus/forgejo-16` heads. For an unmerged change, build locally:

```console
docker build -f Dockerfile.rootless -t ghcr.io/rezuscloud/forgejo:pr-test .
# run with Pattern 2 against any chart version
```

## Notes

- **Multi-arch:** prod images are `amd64+arm64`; match your test node, or let Docker pick.
- **Runners:** a test instance without registered runners just skips Actions —
  [[how-to/register-a-runner]] if your test needs CI to execute.
- **The overlay is the only values file you should need to fork** for a test; if you find yourself copying
  template files, that's a chart change — [[how-to/re-vendor-the-chart]].
- Production deployment (Flux, ImagePolicy, node pinning) is documented in [[reference/maintenance]] — do not
  replicate that machinery for a test; plain Helm is the point of this page.
