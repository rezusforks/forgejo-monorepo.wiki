# Explanation — architecture

Why the distribution is cut into exactly these components, and why the boundaries are mechanical rather than
conventional. The inventory of components is [[reference/components]]; this page is the reasoning.

## The design problem

A fork that adds features on top of a fast-moving upstream has three failure modes:

1. **Merge rot** — every feature patch inside upstream files is a future conflict
2. **Version drift** — fork-branded versions diverge from upstream identity, tooling misreads them
3. **Logic sprawl** — per-fork scripts, per-repo CI, duplicated across forks until they disagree

The architecture answers each mechanically: additive paths, upstream-identity versioning
([[reference/versioning]]), and data-not-code maintenance ([[explanation/sync-model]]). Nothing relies on
reviewer discipline alone.

## The staging pattern — platform vs CLI

The platform (server) and the Go CLI are **one repo, two worlds**, joined only at `go.mod`:

```mermaid
flowchart LR
    subgraph root["root module forgejo.org (platform)"]
        G[cmd/gitea<br/>server]
    end
    subgraph staging["staging/src/forgejo.org (separate modules)"]
        CG[client-go<br/>generated from swagger]
        FJ[fj pkg/cmd<br/>CLI commands]
    end
    BIN[cmd/fj binary] -->|imports| FJ
    FJ -->|imports| CG
    G -.->|never imports| CG
    G -.->|never imports| FJ
    SW[templates/swagger/v1_json.tmpl] ==>|generates| CG
    CG ==>|generates commands + tests| FJ
```

Why this shape (borrowed wholesale from Kubernetes `staging/`):

- **The CLI tracks the exact server build.** Same repo, same tags, same releases — `client-go` and `fj` can
  never target a stale API, because their API surface is *generated* from the server's own swagger template at
  merge time.
- **The server stays pristine.** Separate import trees mean the server build never links CLI/client
  dependencies; upstream's dependency surface is untouched (the whole point of "ours is additive").
- **External consumption stays possible.** The modules are publishable standalone (`replace` only binds the
  in-tree checkout), like `k8s.io/client-go`.

The Rust `fj` CLI (separate repos) is the *other* answer to the same problem — general-purpose operator
tooling against any instance, synced to its own upstream. Both are legitimate; the disambiguation table in
[[reference/components]] decides which one a new capability belongs to.

## The distribution layer — chart and deployment

The vendored chart is deliberately a **drop-in**: upstream forgejo-helm, structurally identical, three deltas
(image repo, appVersion, chart version) re-applied by `hack/sync-forgejo-chart.sh`. Rezuscloud behavior lives
in exactly two places: the overlay directory (`charts/forgejo.rezuscloud/`) and the GitOps values
(`k8s-config/apps/forgejo/`).

This keeps three audiences decoupled: upstream chart maintainers (we take their work wholesale), Rezuscloud
operators (values are theirs alone), and the release machinery (derives chart versions, never edits the
chart). A hand-edited vendored file would silently vanish at the next re-vendor — the mechanism enforces the
separation, not the convention.

Production is deliberately **continuous** (Flux ImagePolicy over the dev channel) rather than
release-window-based: every green merge to the release branch rolls out. The stable channel exists for
pinning and rollback, not as the default flow.

## Runners as a fleet, not a feature

The platform's scheduler is upstream code we don't touch; capacity is entirely outside the repo. The label
taxonomy ([[reference/runners]]) is the only contract between the two. New platform support = new runner
entries + labels; the merge surface is zero.

## The maintenance system as a component

Fork-maintenance is itself layered: **model** (mapping table + signatures, as data in the GitOps repo) vs
**transport** (this repo's `sync.yml` — self-hosted — or the shared engine for other forks). The fork repo
carries the generic workflow *text* but zero fork-specific logic beyond the `ROWS` table. Deep design:
[[explanation/sync-model]].

## Why not a plain fork with a branch?

Because every property above would then depend on discipline. The staging layout makes server/CLI separation
a property of the import graph; signatures make delta survival a gate; derivation makes versions a function
of tags; row operations make upgrades a table edit. Each boundary is enforced by something that fails loudly
— see [[explanation/design-principles]] for the full catalog.
