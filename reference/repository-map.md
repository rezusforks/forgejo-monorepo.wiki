# Reference — repository map

Every path in `rezuscloud/forgejo` (branch `rezus/forgejo-16`), with ownership. The ownership column is the
whole point: **ours = additive or signature-protected; upstream = everything else.**

## Root of the tree

| Path | Owner | Contents |
|---|---|---|
| `main.go`, `cmd/` (except `cmd/fj`) | upstream | server entrypoints (`cmd/gitea` = the Forgejo server) |
| `models/`, `modules/`, `routers/`, `services/` | upstream | server internals |
| `templates/` | upstream + ours-regen | UI templates; `templates/swagger/v1_json.tmpl` is the API source of truth the SDK regen consumes |
| `web_src/`, `public/`, `assets/` | upstream | frontend |
| `tests/` | upstream | server tests (integration/e2e) |
| `go.mod`, `go.sum` | upstream + **patched** | the only patched upstream files — staging `require`+`replace` lines; signature-protected |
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
| `charts/forgejo.rezuscloud/` | Rezuscloud overlay docs: `REZUSCLOUD.md`, `values-rc-testing.yaml` |
| `distributions/` | **intentionally empty** — used to hold hand-edited version `.env` files, removed by the upstream-identity versioning change ([[reference/versioning]]) |
| `docs/arch/` | RIG / SCIP code-graph artifacts (`forgejo-fj.scip`, `forgejo-client-go.scip`, `forgejo.map.txt`) — consumed by the architecture/review tooling, not by the build |

## Where related things live (outside this repo)

| Thing | Location |
|---|---|
| fork definition (mapping table, patches, signatures, validation) | `platform/harmostes/fork-maintenance/forks/forgejo.yaml` (GitOps repo) |
| fork-maintenance engine + canonical skill | `platform/fork-maintenance/` (GitOps repo); skill synced to `~/.agents/skills/fork-maintenance/` |
| production deployment | `k8s-config/apps/forgejo/` (HelmRelease, values, ImagePolicy) |
| K8s runner fleet | `k8s-iac/modules/codeberg-runner` |
| Rust `fj` CLI + API client | `rezuscloud/forgejo-cli`, `rezuscloud/forgejo-api` |
| this wiki | `rezuscloud/forgejo.wiki` |

Component responsibilities and boundaries: [[reference/components]]. Why the tree is shaped this way:
[[explanation/architecture]].
