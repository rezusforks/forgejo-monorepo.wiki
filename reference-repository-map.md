# Reference — repository map

Every path in the repository, with ownership. The ownership column is the whole point: **ours = additive or
signature-protected; upstream = everything else.** Version specifics (which release line is current) are
data in `sync.yml`'s `ROWS`, never properties of these paths.

What each upstream layer *does* (routers/services/models/modules data flow) is documented upstream — the
canonical high-level component overview is [Forgejo's architecture
doc](https://forgejo.org/docs/latest/contributor/architecture/) (bird's-eye view + code map). This page only
answers the fork's question: who owns which path.

## Root of the tree

| Path | Owner | Contents |
|---|---|---|
| `main.go`, `cmd/` (except `cmd/fj`) | upstream | server entrypoints (`cmd/gitea` = the Forgejo server) |
| `models/`, `modules/`, `routers/`, `services/` | upstream | server internals |
| `templates/` | upstream + ours-regen | UI templates; `templates/swagger/v1_json.tmpl` is the API source of truth the SDK regen consumes |
| `web_src/`, `public/`, `assets/` | upstream | frontend |
| `tests/` | upstream | server tests (integration/e2e) |
| `go.mod`, `go.sum` | upstream + **patched** | the only patched upstream files — staging `require`+`replace` blocks; signature-protected |
| `Makefile`, `build/`, `contrib/`, `tools/`, `hack/` | upstream (+ ours: `hack/sync-forgejo-chart.sh`) | build machinery |
| `.github/workflows/` | **ours** | `sync.yml`, `dev-build.yml`, `release.yml` — the only CI files |
| `.github/fork/sync-validate.sh` | **ours** | post-merge invariant gates |

## Additive roots (ours; upstream has none of these paths)

| Path | Contents |
|---|---|
| `staging/src/forgejo.org/client-go/` | Go module `forgejo.org/client-go` — API client generated from the swagger template; includes `./gen` (the generator) |
| `staging/src/forgejo.org/fj/` | Go module `forgejo.org/fj` — CLI command library (`pkg/cmd/`) + integration tests (`tests/integration/`), both partly generated |
| `cmd/fj/` | `fj` binary entrypoint — root module; imports `forgejo.org/fj/pkg/cmd` (analogue of `cmd/kubectl`) |
| `charts/forgejo/` | vendored upstream `forgejo-helm` chart (drop-in; deltas: image repo, appVersion, chart version) |
| `charts/forgejo.rezuscloud/` | Rezuscloud overlay: `REZUSCLOUD.md`, `values-rc-testing.yaml` |
| `distributions/` | **intentionally empty** — used to hold hand-edited version `.env` files, removed by the upstream-identity versioning change ([[reference-versioning]]) |
| `docs/arch/` | RIG / SCIP code-graph artifacts — consumed by architecture/review tooling, not by the build |

## Branches

| Branch | Role |
|---|---|
| `rezus/forgejo-<major>` (one per line; the current one is the repo default) | release branch — upstream line + our delta; only green merges land here |
| `conflict/<theirs>-<date>` | transient, created by sync on conflicts; resolved via PR, then absorbed |
| feature branches (`rz/…`) | normal development; merge into the release branch |

Component responsibilities and boundaries: [[reference-components]]. Why the tree is shaped this way:
[[explanation-architecture]].
