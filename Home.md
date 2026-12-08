# Rezuscloud Forgejo Distribution

This is the wiki for [`github.com/rezuscloud/forgejo-monorepo`](https://github.com/rezuscloud/forgejo-monorepo) — a
distribution of [Forgejo](https://forgejo.org) built from an upstream release line with additive Rezuscloud
features, kept **continuously synced with upstream** by in-repo workflows, and published as **container
images, an OCI Helm chart, and the `fj` CLI binary**.

It documents this repository's design and implementation — nothing else. Deployments, runner fleets, and
external tooling consume the published artifacts; they are deliberately outside this repo's walls
([[explanation-design-principles]]). Versions below are written generically (`X.Y.Z`, `<major>`): the repo
tracks whatever upstream release line its mapping table names, and lines are added/retired as rows, not
hardcoded.

## What the repository is

```mermaid
flowchart LR
    subgraph upstream["codeberg.org/forgejo/forgejo"]
        UP["upstream release line<br/>v&lt;major&gt;.0/forgejo"]
    end
    subgraph repo["rezuscloud/forgejo-monorepo · release branch rezus/forgejo-&lt;major&gt;"]
        SERVER["Platform — Forgejo server<br/>upstream + minimal go.mod patches"]
        CLI["CLI — Go, in-tree<br/>staging/ client-go + fj<br/>binary in cmd/fj"]
        CHART["Chart — vendored upstream<br/>forgejo-helm + Rezuscloud overlay"]
        SYNC["sync.yml + sync-validate.sh<br/>daily upstream merge"]
        BUILD["dev-build.yml / release.yml<br/>image + chart + binary"]
    end
    subgraph artifacts["Published artifacts (GHCR)"]
        IMG["forgejo image — dev channel + stable"]
        CH["oci://…/charts/forgejo"]
        FJ["fj binary"]
    end

    UP -->|daily merge| SYNC --> SERVER
    CLI -.->|generated from server swagger| SERVER
    SYNC -->|green push| BUILD
    SERVER & CHART & CLI --> BUILD
    BUILD --> IMG & CH & FJ
```

| Component | Lives in | Canonical doc |
|---|---|---|
| Platform (server) | root module `forgejo.org` | [[reference-repository-map]] |
| CLI — API client | `staging/src/forgejo.org/client-go` | [`staging/README.md`](https://github.com/rezuscloud/forgejo-monorepo/blob/HEAD/staging/README.md) |
| CLI — commands + binary | `staging/src/forgejo.org/fj` + `cmd/fj` | [`staging/README.md`](https://github.com/rezuscloud/forgejo-monorepo/blob/HEAD/staging/README.md) |
| Chart | `charts/forgejo-monorepo` + `charts/forgejo-monorepo` | `charts/forgejo-monorepo/REZUSCLOUD.md` |
| Upstream sync + builds | `.github/workflows/` + `.github/fork/` | [[reference-workflows]] |

## Navigate (Diátaxis)

| Quadrant | Pages | Read when |
|---|---|---|
| **Tutorials** (learning) | [[tutorials-explore-the-codebase]], [[tutorials-first-change]] | you're new here |
| **How-to guides** (tasks) | [[how-to-keep-the-fork-updated]], [[how-to-resolve-a-sync-conflict]], [[how-to-add-a-feature]], [[how-to-expose-an-api-feature-in-fj]], [[how-to-expose-an-api-feature-in-fj-mcp]], [[how-to-cut-a-release]], [[how-to-re-vendor-the-chart]], [[how-to-test-a-build]] | you need to *do* something |
| **Reference** (information) | [[reference-repository-map]], [[reference-components]], [[reference-versioning]], [[reference-workflows]] | you need to *look something up* |
| **Explanation** (understanding) | [[explanation-architecture]], [[explanation-sync-model]], [[explanation-design-principles]] | you need to know *why* |
