# Explanation — architecture

Why the repository is cut into exactly these components, and why the boundaries are mechanical rather than
conventional. The inventory of components is [[reference-components]]; this page is the reasoning.

## The design problem

A fork that adds features on top of a fast-moving upstream has three failure modes:

1. **Merge rot** — every feature patch inside upstream files is a future conflict
2. **Version drift** — fork-branded versions diverge from upstream identity, and tooling misreads them
3. **Logic sprawl** — per-fork scripts and per-repo CI duplicated until they disagree

The architecture answers each mechanically: additive paths, upstream-identity versioning
([[reference-versioning]]), and generic workflows driven by data ([[explanation-sync-model]]). Nothing
relies on reviewer discipline alone.

## The staging pattern — platform vs CLI

The platform (server) and the CLI are **one repo, two worlds**, joined only at `go.mod`:

```mermaid
flowchart LR
    subgraph root["root module forgejo.org (platform)"]
        G[cmd/gitea server]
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
  never target a stale API, because their API surface is *generated* from the server's own swagger template
  at merge time.
- **The server stays pristine.** Separate import trees mean the server build never links CLI/client
  dependencies; upstream's dependency surface is untouched (the whole point of "ours is additive").
- **Commands and their tests are one derivation.** `gen/polish.json` describes a command (operation,
  flags, rendering) and its test (values, expected output, raw-API post-condition) together; the generator
  derives everything else and refuses what it cannot carry. The procedure is
  [[how-to-expose-an-api-feature-in-fj]].
- **External consumption stays possible.** The modules are publishable standalone (`replace` only binds the
  in-tree checkout), like `k8s.io/client-go`.

## The chart layer — drop-in vendoring

The vendored chart is deliberately a **drop-in**: upstream forgejo-helm, structurally identical, three
deltas (image repo, appVersion, chart version) re-applied by `the vendor-bump workflow (chart)`. Rezuscloud
behavior lives in exactly two places: the overlay directory (`charts/forgejo-monorepo/`) and the values a
consumer supplies.

This keeps three audiences decoupled: upstream chart maintainers (we take their work wholesale),
Rezuscloud operators (overlay is ours alone), and the release machinery (derives chart versions, never
edits the chart). A hand-edited vendored file would silently vanish at the next re-vendor — the mechanism
enforces the separation, not the convention.

## Published artifacts as the boundary

The repository's responsibility ends at **what it publishes**: a container image, an OCI chart, the `fj`
binary — versioned by the upstream-identity grammar, multi-arch, on GHCR. Consumption is deliberately
external: any deployment can `helm install` the chart with its own values, tracking the dev channel or
pinning a stable tag; CI execution resolves on whatever runner fleet the hosting instance provides.

This boundary is what keeps the repo free of deployment-specific and instance-specific logic. The test a
diff must pass: *does this change belong to building the distribution, or to running it?* Only the former
belongs here.

## Why not a plain fork with a branch?

Because every property above would then depend on discipline. The staging layout makes server/CLI
separation a property of the import graph; signatures make delta survival a gate; derivation makes
versions a function of tags; row operations make major upgrades a table edit. Each boundary is enforced by
something that fails loudly — see [[explanation-design-principles]] for the catalog.
