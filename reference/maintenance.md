# Reference — maintenance machinery

The fork is maintained by the **fork-maintenance system**: one shared model, per-fork *data*. For this repo
the transport is **self-hosted** (the workflows live in the fork repo itself); the *model* lives as data in the
GitOps repo. Model and guarantees: [[explanation/sync-model]]. Operational procedures: [[how-to/keep-the-fork-updated]],
[[how-to/resolve-a-sync-conflict]].

## The fork definition (the model, as data)

`platform/harmostes/fork-maintenance/forks/forgejo.yaml` — canonical, mirrored here as reference:

```yaml
name: forgejo
upstream:
  url: https://codeberg.org/forgejo/forgejo
fork:
  url: https://github.com/rezuscloud/forgejo
  platform: github
  token_env: GITHUB_TOKEN
mappings:
  - theirs: v16.0/forgejo      # upstream release line
    ours:   rezus/forgejo-16   # our superset (GitHub default)
    tags:   derive             # v16.0.2 → v16.0.2-rezus.N (deliberate cuts)
    transport: self-hosted     # sync.yml in the fork repo
patches:
  - file: go.mod
    description: "staging module require+replace (k8s-style monorepo: client-go + fj)"
    signature: "forgejo.org/client-go => ./staging/src/forgejo.org/client-go"
additive_paths: [staging/, cmd/fj/, charts/forgejo.rezuscloud/, distributions/, docs/arch/forgejo-fj.scip]
validation:
  go_build:
    - {module: staging/src/forgejo.org/client-go, packages: [./...]}
    - {module: staging/src/forgejo.org/fj,        packages: [./...]}
    - {module: .,                                 packages: [./cmd/fj]}
  signatures:
    - "go.mod: forgejo.org/client-go => ./staging/src/forgejo.org/client-go"
    - "go.mod: forgejo.org/fj => ./staging/src/forgejo.org/fj"
```

The engine politely declines this fork (`sync-fork.sh forgejo` → exit 0): self-hosted rows are the fork repo's
own `sync.yml`. Other forks (dapr, signoz, llama-cpp) run on the engine transport — same model, different
transport.

## Workflows in this repo

### `sync.yml` — daily upstream merge

- **Triggers:** cron `0 3 * * *`, manual dispatch. Concurrency `group: sync`, serialized.
- **Walks the mapping table** (`ROWS` env): for `v16.0/forgejo → rezus/forgejo-16`
  - invariant holds → no-op
  - merge clean → validate → (commit regen output) → **push** (which fires dev-build)
  - conflicts → conclude with markers on `conflict/<theirs>-<date>`, open ONE PR labeled
    `needs-conflict-resolution`
  - validation red → push nothing; retried next run (idempotent)
- **Auth:** `SYNC_TOKEN` PAT (pushes must trigger dev-build — `GITHUB_TOKEN` wouldn't).

### `.github/fork/sync-validate.sh` — the invariant gates

Runs after every merge, before push. Four gates:

1. **SDK regen** — if `templates/swagger/v1_json.tmpl` changed: strip template syntax, regenerate
   `client-go` + `fj` commands + `fj` integration tests
2. **`go mod tidy`** — replace graph consistent
3. **Builds** — `client-go ./...`, `fj ./...`, root `./cmd/fj` (the `-o /dev/null` dance avoids a binary
   colliding with the module path)
4. **Signatures** — every `validation.signatures` entry greps true in its file; a lost signature = the merge
   dropped our delta = fail loudly

### `dev-build.yml` — the dev channel

Push to `rezus/forgejo-16` → multi-arch image with the tag set from [[reference/versioning]] (order tag
`16.0.2-dev.NNNNNN`, addressable `-dev-<sha8>`, mutable `dev-16`/`dev`). Identity is discovered live from
upstream tags — never stored. Never cuts releases.

### `release.yml` — the stable channel

Tag `v*-rezus.*` (or dispatch with a version input) → server image + `fj` binary + chart, all derived from
the tag. **No per-PR CI lives here** — PR validation runs centrally in the fork-maintenance workflow before
any sync PR merges.

## Deployment (production)

`k8s-config/apps/forgejo/` — Flux HelmRelease over the OCI chart:

- `image.fullOverride` annotated `{"$imagepolicy": "flux-system:forgejo-dev"}` — continuously digest-committed
- pod pinned to the OCI **control-plane** node (tolerated taint) so `git.rezus.cloud` survives worker-node
  outages; multi-arch image so arm64 control-plane is fine
- git storage on JuiceFS with writeback **disabled** permanently (writeback caused data loss; perf is
  metadata-latency-bound, not write-cache-bound)
- CNPG Postgres + Valkey, SSH via loadbalancer, backups — see the values files for the full picture

The one-way relationship: the fork repo builds artifacts; the GitOps repo decides what runs. Never encode a
deployment decision in a workflow, never encode a build decision in Helm values.
