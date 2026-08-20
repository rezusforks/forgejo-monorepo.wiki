# Tutorial — explore the codebase

**Goal:** in ~30 minutes, understand where every component lives, which parts are upstream and which are ours,
and how the pieces stay separated. You will walk the repo, not change it.

## 1. Get the repo

```console
git clone --branch rezus/forgejo-16 https://github.com/rezuscloud/forgejo.git
cd forgejo
```

`rezus/forgejo-16` is the **release branch** — upstream `v16.0/forgejo` plus our additions. It is the repo's
default branch. Upstream is also wired as a remote by the sync machinery (`codeberg.org/forgejo/forgejo`).

## 2. Separate upstream from ours

The single most useful mental filter in this repo:

- **Upstream**: everything the server needs — `cmd/`, `models/`, `modules/`, `routers/`, `services/`,
  `templates/`, `web_src/`, `tests/`, `main.go`, `go.mod` (modulo two lines — step 4).
- **Ours (additive)**: directories upstream does not have, so upstream merges can never conflict with them:

```console
staging/                    # in-tree Go modules: client-go + fj (CLI)
cmd/fj/                     # the fj binary entrypoint (root module)
charts/forgejo/             # vendored upstream forgejo-helm chart
charts/forgejo.rezuscloud/  # Rezuscloud chart overlay + docs
distributions/              # intentionally empty — see reference/versioning
docs/arch/                  # RIG / SCIP code-graph artifacts
```

Confirm it yourself:

```console
git log --oneline v16.0.2..HEAD --grep '^RZ/'
```

Every maintenance commit carries the `RZ/` subject prefix — that's our delta, and it is small on purpose.

## 3. Meet the staging pattern (the platform/CLI boundary)

Read [`staging/README.md`](https://github.com/rezuscloud/forgejo/blob/rezus/forgejo-16/staging/README.md) — it is
the canonical description. The short version, using the Kubernetes analogy it borrows:

| Kubernetes | This repo | Role |
|---|---|---|
| `staging/src/k8s.io/client-go` | `staging/src/forgejo.org/client-go` | Go API client, generated from swagger |
| `staging/src/k8s.io/kubectl` | `staging/src/forgejo.org/fj` | CLI command library |
| `cmd/kubectl` | `cmd/fj` | the binary (root module) |

Walk it:

```console
ls staging/src/forgejo.org/          # client-go, fj — two independent Go modules
cat cmd/fj/fj.go                     # ~10 lines: imports forgejo.org/fj/pkg/cmd, executes
grep -A3 'replace (' go.mod          # the ONLY patch the server module carries
```

The boundary is one-directional: the **server never imports the staging modules**. They are separate import
trees wired in by `replace` directives so one checkout builds everything.

## 4. Find the two patched upstream files

We patch `go.mod` (and only it) — two `require` + two `replace` lines binding the staging modules:

```console
grep -E 'forgejo.org/(client-go|fj)' go.mod
```

These lines are the fork's **patch signatures**: `sync-validate.sh` fails loudly if an upstream merge drops
them. The full signature list lives in the fork definition (see [[reference/maintenance]]).

## 5. Meet the distribution layer

```console
ls charts/forgejo/                   # upstream forgejo-helm chart, vendored verbatim
ls charts/forgejo.rezuscloud/        # our overlay: REZUSCLOUD.md + values-rc-testing.yaml
cat charts/forgejo.rezuscloud/REZUSCLOUD.md
```

The vendored chart is a **drop-in**: structurally identical to upstream, differing only in default image
repository and `Chart.appVersion`. Rezuscloud-specific values never go in it — they go in the overlay or in the
production values (`k8s-config/apps/forgejo/`).

## 6. Meet the maintenance machinery

Three workflows in `.github/workflows/` (this repo carries only these):

```console
grep -l . .github/workflows/*.yml    # sync.yml, dev-build.yml, release.yml
cat .github/fork/sync-validate.sh    # the invariant gates run after every upstream merge
```

- `sync.yml` — daily: merge upstream into our branch, validate, push (or open a conflict PR).
- `dev-build.yml` — on every push to the release branch: build the dev-channel image.
- `release.yml` — tag-triggered only: builds the stable image + `fj` binary + chart.

The *model* (what to sync, signatures, validation contract) lives outside this repo, as data:
`platform/harmostes/fork-maintenance/forks/forgejo.yaml` in the GitOps repo.

## 7. Where things run

Production is `git.rezus.cloud`: the Flux `HelmRelease` in `k8s-config/apps/forgejo/` continuously tracks the
dev-channel image (`16.0.2-dev.NNNNNN`) via an `ImagePolicy`. CI jobs execute on self-hosted runners
([[reference/runners]]). Humans and agents talk to the instance with the Rust `fj` CLI
([[reference/components]] — note the two `fj`s).

## You now know

- what's upstream vs ours, and why that separation is mechanical (additive paths + signatures)
- where the platform ends and the CLI begins (staging modules + `cmd/fj`)
- where distribution config lives (chart overlay, GitOps values) — never in the vendored chart
- what keeps it all current (sync + dev-build + release, driven by a data-only fork definition)

Next: [[tutorials/first-change]].
