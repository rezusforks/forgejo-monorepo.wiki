# Reference — components

The distribution is a set of components with strict boundaries. Each row is one component: one repo or one
module, one artifact, one channel, one source of truth. **Nothing spans two rows.**

## The matrix

| # | Component | Language/build | Lives in | Ships as | Consumes |
|---|---|---|---|---|---|
| 1 | **Platform** (Forgejo server) | Go | `rezuscloud/forgejo` root module (`forgejo.org`), `cmd/gitea` | container image `ghcr.io/rezuscloud/forgejo` | nothing of ours — **does not import the staging modules** |
| 2 | **CLI — Go, in-tree** (`forgejo.org/fj` + `client-go`) | Go modules | `staging/src/forgejo.org/{client-go,fj}` + binary `cmd/fj` | `fj` binary (release attachment) | the swagger template (generates client + commands); client-go |
| 3 | **CLI — Rust, external** | Rust | `rezuscloud/forgejo-cli` (+ `rezuscloud/forgejo-api` API crate) | `fj` binary (`~/.cargo/bin`) | the running instance's REST API (Actions logs et al.) |
| 4 | **Chart / distribution** | Helm | `charts/forgejo` (vendored) + `charts/forgejo.rezuscloud` (overlay) | OCI chart `ghcr.io/rezuscloud/charts/forgejo` | image from #1 |
| 5 | **Deployment** | YAML (Flux) | `k8s-config/apps/forgejo` | the production release on the cluster | chart from #4, image from #1 |
| 6 | **Runners** | docker / helm / tf | hosts + `k8s-iac/modules/codeberg-runner` | CI capacity (labels) | instance API (poll) |
| 7 | **Maintenance** | bash + YAML data | fork repo `.github/` + GitOps `platform/fork-maintenance` | the daily sync, PR validation, releases | everything above |

## Disambiguation: the two `fj`s

Both are called `fj`. They are different programs by different authors with different purposes:

| | `fj` — Go, in-tree (#2) | `fj` — Rust, external (#3) |
|---|---|---|
| origin | ours; k8s-staging analogue of `kubectl`/`client-go` | upstream `forgejo-contrib/forgejo-cli`, forked |
| source | generated from the server's swagger template + hand-written commands | upstream + our additions (`fj actions logs`, `fj actions jobs`) |
| built by | `release.yml` from `./cmd/fj`, versioned with the server | normal Rust builds; its own upstream sync |
| used for | distribution-native CLI, always matching the exact server build | day-to-day humans/agents driving any Forgejo instance |

Rule of thumb: if it must track *this* server build exactly → Go in-tree CLI; if it's general operator
tooling → Rust CLI. The Rust forks retire when upstream ships log support (upstream issue open);
the Go in-tree CLI is permanent distribution surface.

## Boundary rules (machine-checked, not aspirational)

1. **Server ⊄ staging** — the server never imports `forgejo.org/client-go` or `forgejo.org/fj`; separate
   import trees, wired only by root `go.mod` `replace` (proved by: staging deps never leak into the server
   build; `cmd/fj` building from the root module proves the replace graph).
2. **Staging modules never import server internals** — they consume the API surface (client-go) like any
   external consumer.
3. **Chart overlay ⊄ vendored chart** — Rezuscloud values live in the overlay/GitOps; the vendored chart stays
   a drop-in (proved by `hack/sync-forgejo-chart.sh` re-applying only the three deltas).
4. **Maintenance logic is data + one engine** — per-fork differences are rows in the fork definition, never
   per-fork script copies (the GitOps engine serves other forks; this repo self-hosts its sync because the
   fork repo itself is the transport).
5. **Runners are fleet data, not instance config** — labels/platforms declared per-runner
   ([[reference/runners]]), jobs target labels; the instance neither knows nor cares where they run.

Why these particular cuts: [[explanation/architecture]]. How to respect them when adding code:
[[how-to/add-a-feature]].
