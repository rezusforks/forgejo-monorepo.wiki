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
| `Makefile`, `build/`, `contrib/`, `tools/`, `hack/` | upstream (+ ours: `the vendor-bump workflow (chart)`) | build machinery |
| `.github/workflows/` | **ours** | `sync.yml`, `dev-build.yml`, `ci.yml` (per-PR fj integration vs ephemeral Forgejo), `release.yml` — the only CI files |
| `.github/fork/sync-validate.sh` | **ours** | post-merge invariant gates |

## Additive roots (ours; upstream has none of these paths)

| Path | Contents |
|---|---|
| `staging/src/forgejo.org/client-go/` | Go module `forgejo.org/client-go` — API client generated from the swagger template; includes `./gen` (the generator) |
| `staging/src/forgejo.org/fj/` | Go module `forgejo.org/fj` — CLI command library (`pkg/cmd/`) + integration tests (`tests/integration/`), both partly generated |
| `cmd/fj/` | `fj` binary entrypoint — root module; imports `forgejo.org/fj/pkg/cmd` (analogue of `cmd/kubectl`) |
| `charts/forgejo-monorepo/` | vendored upstream `forgejo-helm` chart (drop-in; deltas: image repo, appVersion, chart version) |
| `charts/forgejo-monorepo/` | Rezuscloud overlay: `REZUSCLOUD.md`, `values-rc-testing.yaml` |
| `distributions/` | policy note only — a `README.md` documenting why the former hand-edited version `.env` files are gone (upstream-identity versioning, [[reference-versioning]]) |
| `runner/` | vendored **pristine upstream forgejo/runner** tree (pin: `runners/RUNNER_UPSTREAM`, bump via `the vendor-bump workflow (runner)` — the `charts/forgejo-monorepo` pattern); upstream ships linux-only binaries, so `release.yml` builds darwin release assets from this tree (monorepo issue #89) |
| `runners/` | runner-fleet management logic outside Kubernetes: the fleet-managed `forgejo_runner` role (sovereignai-iac) installs the darwin runner (pinned `rezuscloud/forgejo-monorepo-runner` fork binary, sha256-verified) as a user LaunchAgent with host-schema labels (`macos-arm64:host`) — upstream ships linux-only runner binaries; fork issue #87 / PR #88 |

## Branches

| Branch | Role |
|---|---|
| `rezus/dev` | the **delta trunk** — fork-side development lands here (PRs base it; the dev-workflow declaration names it as the working base). Every sync walk merges it into each release line after the upstream merge (`RZ/sync: merge trunk …`), same gates — so a capability added once exists on every major. Not the forge default: that is deliberately the release line (what prod runs). |
| `rezus/forgejo-<major>` (one per tracked line; the fleet runs the newest) | release branch — upstream line + the trunk delta. Written by the machinery (sync walks, trunk merges) and by merges; never by hand. |
| `conflict/<theirs>-<date>`, `conflict/trunk-rezus-<line>` | transient, created by the machinery when a merge (upstream or trunk→line) conflicts; resolved via PR, then absorbed |
| feature branches (`rz/…`, `<type>/<issue#>-<slug>`) | normal development; merge into the delta trunk (`rezus/dev`) |

Component responsibilities and boundaries: [[reference-components]]. Why the tree is shaped this way:
[[explanation-architecture]].
