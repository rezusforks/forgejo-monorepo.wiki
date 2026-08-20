# Tutorial — explore the codebase

**Goal:** in ~30 minutes, understand where every component lives, which parts are upstream and which are
ours, and how the pieces stay separated. You will walk the repo, not change it.

## 1. Get the repo

```console
git clone https://github.com/rezuscloud/forgejo.git
cd forgejo
```

The default branch is the **release branch**, named `rezus/forgejo-<major>` — one per tracked upstream major.
It is upstream's release line plus our additions. Upstream (`codeberg.org/forgejo/forgejo`) is wired as a
remote by the sync machinery. Which major is current is *data* (the mapping table in `sync.yml`), never an
assumption — check with `git branch -r` or read the `ROWS` env in `.github/workflows/sync.yml`.

## 2. Separate upstream from ours

The single most useful mental filter in this repo:

- **Upstream**: everything the server needs — `cmd/` (except `cmd/fj`), `models/`, `modules/`, `routers/`,
  `services/`, `templates/`, `web_src/`, `tests/`, `main.go`, `go.mod` (modulo two patch blocks — step 4).
- **Ours (additive)**: directories upstream does not have, so upstream merges can never conflict with them:

```console
staging/                    # in-tree Go modules: client-go + fj (CLI)
cmd/fj/                     # the fj binary entrypoint (root module)
charts/forgejo/             # vendored upstream forgejo-helm chart
charts/forgejo.rezuscloud/  # Rezuscloud chart overlay + docs
distributions/              # intentionally empty — see reference/versioning
docs/arch/                  # RIG / SCIP code-graph artifacts
```

Confirm the delta yourself — every maintenance commit carries the `RZ/` subject prefix:

```console
git log --oneline vX.Y.Z..HEAD --grep '^RZ/'    # any upstream tag on the line
```

The delta is small on purpose; that is the design working.

## 3. Meet the staging pattern (the platform/CLI boundary)

Read [`staging/README.md`](https://github.com/rezuscloud/forgejo/blob/HEAD/staging/README.md) — it is the
canonical description. The short version, using the Kubernetes analogy it borrows:

| Kubernetes | This repo | Role |
|---|---|---|
| `staging/src/k8s.io/client-go` | `staging/src/forgejo.org/client-go` | Go API client, generated from swagger |
| `staging/src/k8s.io/kubectl` | `staging/src/forgejo.org/fj` | CLI command library |
| `cmd/kubectl` | `cmd/fj` | the binary (root module) |

Walk it:

```console
ls staging/src/forgejo.org/          # client-go, fj — two independent Go modules
cat cmd/fj/fj.go                     # ~10 lines: imports forgejo.org/fj/pkg/cmd, executes
grep -A4 'replace (' go.mod          # the ONLY patch the server module carries
```

The boundary is one-directional: the **server never imports the staging modules**. They are separate import
trees wired in by `replace` directives so one checkout builds everything.

## 4. Find the patched upstream files

We patch `go.mod` (and only it) — the `require` + `replace` blocks binding the staging modules:

```console
grep -E 'forgejo.org/(client-go|fj)' go.mod
```

These lines are the fork's **patch signatures**: `.github/fork/sync-validate.sh` fails loudly if an upstream
merge drops them. Every patched upstream file must have such a signature ([[how-to-add-a-feature]]).

## 5. Meet the chart layer

```console
ls charts/forgejo/                   # upstream forgejo-helm chart, vendored verbatim
ls charts/forgejo.rezuscloud/        # our overlay: REZUSCLOUD.md + values-rc-testing.yaml
cat charts/forgejo.rezuscloud/REZUSCLOUD.md
```

The vendored chart is a **drop-in**: structurally identical to upstream, differing only in default image
repository, `Chart.appVersion`, and chart version. Rezuscloud-specific values never go in it — they go in the
overlay or in whatever values the consumer supplies.

## 6. Meet the maintenance machinery

Three workflows and one script carry the whole maintenance system:

```console
ls .github/workflows/                # sync.yml, dev-build.yml, release.yml
cat .github/fork/sync-validate.sh    # the invariant gates run after every upstream merge
```

- `sync.yml` — daily: merge upstream into our branch, validate, push (or open a conflict PR).
- `dev-build.yml` — on every push to the release branch: build the dev-channel image.
- `release.yml` — tag-triggered only: builds the stable image + `fj` binary + chart.

The only fork-specific datum in `sync.yml` is the `ROWS` mapping table; everything else in the file is
generic. Deep dive: [[explanation-sync-model]]; full inventory: [[reference-workflows]].

## 7. What the repo publishes

The repo's responsibility ends at **published artifacts**: a container image (dev channel + stable tags),
an OCI chart, and the `fj` binary — all under GHCR, versioned by the upstream-identity grammar
([[reference-versioning]]). Anyone can consume them: `helm install` the chart, pull the image, download the
binary. CI jobs defined in this repo's workflows declare standard `runs-on` labels; where they execute is a
property of the hosting instance's runner fleet, not of this repo ([[reference-workflows]], last section).

## You now know

- what's upstream vs ours, and why the separation is mechanical (additive paths + signatures)
- where the platform ends and the CLI begins (staging modules + `cmd/fj`)
- where chart/distribution config lives (overlay — never in the vendored chart)
- what keeps it current (sync + dev-build + release, driven by one data table)
- what the repo ships and where its responsibility ends

Next: [[tutorials-first-change]].
