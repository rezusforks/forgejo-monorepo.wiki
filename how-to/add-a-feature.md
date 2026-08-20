# How-to — add a feature

**Task:** add a capability to the distribution in the right place, so it never overlaps existing logic and
never conflicts with upstream. The placement decision *is* the design; the enforcement mechanisms behind it are
in [[explanation/design-principles]].

## 0. Check for overlap first

Before creating anything (command, package, config file), search for an equivalent:

```console
rg -l '<capability keywords>' staging/ cmd/fj/ charts/forgejo.rezuscloud/
```

If something adjacent exists, **extend it** — consolidation beats creation. If you're unsure what exists, read
[[reference/repository-map]] before writing anything.

## 1. The placement decision tree

```mermaid
flowchart TD
    Q[New capability] --> S{Server behavior?}
    S -->|yes| SP[patch an upstream file<br/>NEEDS signature — see step 4]
    S -->|no| C{Client / CLI surface?}
    C -->|yes| STG[staging module:<br/>client-go or fj]
    C -->|no| D{Deployment / distribution?}
    D -->|yes| OV[chart overlay or GitOps values]
    D -->|no| M{Sync / maintenance?}
    M -->|yes| GOPS[GitOps fork def / engine — data, not code]
    M -->|no| NEW[additive dir under an existing additive root]
```

## 2. Additive path (the common case)

New directories/files under existing additive roots — `staging/`, `cmd/fj/`, `charts/forgejo.rezuscloud/`,
`docs/arch/` — can never conflict with an upstream merge, because upstream has none of these paths.

Rules that keep the additive layer clean:

- **One capability, one home.** If a client command and server docs both need a string, the string lives in
  the staging module; docs reference it. No copy in the chart overlay.
- **Respect the module boundary.** Code in `staging/src/forgejo.org/fj` imports `forgejo.org/client-go` (via
  the relative staging replace), never the server's internals, never `gitea` packages.
- **Generate rather than write, when surface is derivable.** API-touching commands come from the swagger
  template regen ([[tutorials/first-change]], step 2). Hand-written API plumbing drifts from the server.

## 3. New staging module (only for a genuinely new artifact type)

A *new* module under `staging/src/forgejo.org/` is justified only when the artifact is versioned/consumed
independently (like client-go and fj are). If that's you:

1. create `staging/src/forgejo.org/<name>/` with its own `go.mod` (module `forgejo.org/<name>`)
2. wire the root `go.mod`: `require forgejo.org/<name> v0.0.0` + `replace` to the staging path
3. if it needs client-go: relative replace inside staging (`../client-go`), like `fj` does
4. **add the go.mod signature lines to the fork definition** (GitOps `forks/forgejo.yaml` → `validation:
   signatures`) and to `sync-validate.sh` — a new `replace` the validator doesn't know about is unprotected
5. extend the validation builds list with the new module

## 4. Patching an upstream file (the rare case)

When there is no additive option (a change *inside* upstream logic):

1. keep the patch minimal and idiomatic for upstream review if possible
2. **register it as a signature** — GitOps fork definition, `patches:` + `validation: signatures:` — so
   `sync-validate.sh` fails loudly if a merge drops it. The go.mod staging lines are the existing example:

```yaml
patches:
  - file: go.mod
    description: "staging module require+replace (k8s-style monorepo: client-go + fj)"
    signature: "forgejo.org/client-go => ./staging/src/forgejo.org/client-go"
```

3. every patched file increases future conflict surface — the count should trend down over time, never up

## 5. Wire it into the artifacts

Nothing ships until it's part of a build that CI actually runs:

| Artifact | Where it's built | Wire-in point |
|---|---|---|
| server image | `dev-build.yml` / `release.yml` from `Dockerfile(.rootless)` | automatic — root module |
| `fj` Go binary | `release.yml` from `./cmd/fj` | automatic if under staging/cmd |
| chart | `release.yml` packaging `charts/forgejo` | overlay values only, via [[how-to/re-vendor-the-chart]] |
| deployment | `k8s-config/apps/forgejo` | GitOps values, Flux rolls |

## 6. Before you PR

- local gates green (the four from `sync-validate.sh` — see [[tutorials/first-change]], step 3)
- `RZ/` commit prefix, issue reference
- if you added coupling between components, it must be intended and documented — the adversarial review checks
  ([[explanation/architecture]], boundaries)
