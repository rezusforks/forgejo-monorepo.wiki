# Rezuscloud Forgejo Distribution

This is the wiki for [`github.com/rezuscloud/forgejo`](https://github.com/rezuscloud/forgejo) — a distribution of
[Forgejo](https://forgejo.org) built from the upstream release line (`v16.0/forgejo`) with additive Rezuscloud
features, kept **continuously synced with upstream** by the fork-maintenance system, and deployed continuously
to [git.rezus.cloud](https://git.rezus.cloud) via Flux.

## The components (separated by design)

```mermaid
flowchart LR
    subgraph upstream["codeberg.org/forgejo/forgejo"]
        UP[v16.0/forgejo]
    end
    subgraph fork["rezuscloud/forgejo · branch rezus/forgejo-16"]
        SERVER["Platform<br/>Forgejo server<br/>(upstream + go.mod patches)"]
        CLI["CLI · Go in-tree<br/>staging/ client-go + fj<br/>cmd/fj binary"]
        CHART["Distribution<br/>charts/forgejo (vendored)<br/>+ forgejo.rezuscloud overlay"]
        ARCH["docs/arch/ RIG artifacts"]
    end
    subgraph external["Sibling repos"]
        RUSTCLI["CLI · Rust<br/>rezuscloud/forgejo-cli<br/>rezuscloud/forgejo-api"]
    end
    subgraph ops["Operations"]
        SYNC["sync.yml + sync-validate.sh<br/>(self-hosted transport)"]
        ENGINE["harmostes fork-maintenance<br/>forks/forgejo.yaml (the model)"]
        FLUX["k8s-config/apps/forgejo<br/>Flux HelmRelease + ImagePolicy"]
        RUNNERS["Runners<br/>host docker + k8s-iac module"]
    end

    UP -->|daily merge| SYNC --> SERVER
    ENGINE -.->|mapping table| SYNC
    SERVER -->|dev-build / release| FLUX
    CHART --> FLUX
    FLUX --> PROD[git.rezus.cloud]
    RUNNERS --> PROD
    RUSTCLI -->|talks to| PROD
    CLI -.->|generated from swagger| SERVER
```

| Component | Lives in | Canonical source |
|---|---|---|
| Platform (server) | fork repo root module (`forgejo.org`) | upstream + minimal patches |
| CLI — Go, in-tree | `staging/` + `cmd/fj/` | [`staging/README.md`](https://github.com/rezuscloud/forgejo/blob/rezus/forgejo-16/staging/README.md) |
| CLI — Rust, external | `rezuscloud/forgejo-cli`, `rezuscloud/forgejo-api` | the two repos themselves |
| Distribution (chart) | `charts/forgejo` + `charts/forgejo.rezuscloud` | `charts/forgejo.rezuscloud/REZUSCLOUD.md` |
| Runners | hosts + `k8s-iac` module | [[reference/runners]] |
| Maintenance | fork repo workflows + GitOps `platform/fork-maintenance` | [[reference/maintenance]] |

Two different things are named **`fj`** — the Rust CLI (upstream `forgejo-cli`, forked for Actions-log support) and
the Go in-tree CLI (`forgejo.org/fj` + `cmd/fj`). See [[reference/components]] before touching either.

## Navigate (Diátaxis)

| Quadrant | Pages | Read when |
|---|---|---|
| **Tutorials** (learning) | [[tutorials/explore-the-codebase]], [[tutorials/first-change]] | you're new here |
| **How-to guides** (tasks) | [[how-to/keep-the-fork-updated]], [[how-to/resolve-a-sync-conflict]], [[how-to/add-a-feature]], [[how-to/cut-a-release]], [[how-to/re-vendor-the-chart]], [[how-to/deploy-a-test-instance]], [[how-to/register-a-runner]] | you need to *do* something |
| **Reference** (information) | [[reference/repository-map]], [[reference/components]], [[reference/versioning]], [[reference/maintenance]], [[reference/runners]] | you need to *look something up* |
| **Explanation** (understanding) | [[explanation/architecture]], [[explanation/sync-model]], [[explanation/design-principles]] | you need to know *why* |

**New contributor/agent:** start with [[tutorials/explore-the-codebase]], then [[tutorials/first-change]].
**Operator:** the how-to guides; [[reference/versioning]] for channel questions.
**Reviewer/architect:** [[explanation/architecture]] and [[explanation/design-principles]] — they define what
"correct" looks like in this repo.
