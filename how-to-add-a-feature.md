# How-to — add a feature

**Task:** add a capability to the distribution in the right place, so it never overlaps existing logic and
never conflicts with upstream. The placement decision *is* the design; the enforcement behind it is in
[[explanation-design-principles]].

## 0. Check for overlap first

Before creating anything (command, package, config file), search for an equivalent:

```console
rg -l '<capability keywords>' staging/ cmd/fj/ charts/forgejo-monorepo/
```

If something adjacent exists, **extend it** — consolidation beats creation. If unsure what exists, read
[[reference-repository-map]] first.

## 1. The placement decision tree

```mermaid
flowchart TD
    Q[New capability] --> S{Server behavior?}
    S -->|yes| SP[patch an upstream file<br/>NEEDS signature — see step 4]
    S -->|no| C{Client / CLI surface?}
    C -->|yes| STG[staging module:<br/>client-go or fj]
    C -->|no| D{Chart defaults / distribution docs?}
    D -->|yes| OV[charts/forgejo-monorepo overlay]
    D -->|no| M{Sync / build maintenance?}
    M -->|yes| WF[.github/workflows or .github/fork]
    M -->|no| NEW[additive path under an existing additive root]
```

## 2. Additive path (the common case)

New directories/files under existing additive roots — `staging/`, `cmd/fj/`,
`charts/forgejo-monorepo/` — can never conflict with an upstream merge, because upstream has none of
these paths.

Rules that keep the additive layer clean:

- **One capability, one home.** If a client command and chart docs both need a string, the string lives in
  the staging module; docs reference it. No copy in the overlay.
- **Respect the module boundary.** Code in `staging/src/forgejo.org/fj` imports `forgejo.org/client-go` (via
  the relative staging replace), never the server's internals, never `gitea` packages.
- **Generate rather than write, when surface is derivable.** API-touching commands come from the swagger
  template regen ([[tutorials-first-change]], step 2) and are described, not coded: an operation becomes an
  `fj` command and its live test through `client-go/gen/polish.json`
  ([[how-to-expose-an-api-feature-in-fj]]). Hand-written API plumbing drifts from the server; the pattern
  ends with a check list every implementation runs.

## 3. New staging module (only for a genuinely new artifact type)

A *new* module under `staging/src/forgejo.org/` is justified only when the artifact is versioned/consumed
independently (like client-go and fj are). If that's you:

1. create `staging/src/forgejo.org/<name>/` with its own `go.mod` (module `forgejo.org/<name>`)
2. wire the root `go.mod`: `require forgejo.org/<name> v0.0.0` + `replace` to the staging path
3. if it needs client-go: relative replace inside staging (`../client-go`), like `fj` does
4. **register the new `replace`/`require` lines as signatures** in `.github/fork/sync-validate.sh`
   (`SIGNATURES` array) — a patch the validator doesn't know about is unprotected
5. extend the build list in `sync-validate.sh` with the new module

## 4. Patching an upstream file (the rare case)

When there is no additive option (a change *inside* upstream logic):

1. keep the patch minimal. It is **ours, on the fork** — do not propose or open
   an upstream PR alongside it; upstream work happens only on explicit owner
   demand (see [[explanation-design-principles]], principle 10). An upstream
   PR changes nothing for us: unmerged we still carry the delta; merged it
   arrives through the sync chain on its own release line.
2. **register it as a signature** — add a greppable, stable line from the patch to the `SIGNATURES` array
   in `.github/fork/sync-validate.sh`, so a merge that drops the delta fails loudly. The go.mod staging
   blocks are the existing example:

```text
"go.mod|forgejo.org/client-go => ./staging/src/forgejo.org/client-go"
"go.mod|forgejo.org/fj => ./staging/src/forgejo.org/fj"
```

3. every patched file increases future conflict surface — the count should trend
   down over time, never up

## 5. Wire it into the artifacts

Nothing ships until it's part of a build the workflows actually run:

| Artifact | Built by | Wire-in point |
|---|---|---|
| server image | `dev-build.yml` / `release.yml` from `Dockerfile(.rootless)` | automatic — root module |
| `fj` binary | `release.yml` from `./cmd/fj` | automatic — staging + cmd |
| chart | `release.yml` packaging `charts/forgejo-monorepo` | overlay values only, via [[how-to-re-vendor-the-chart]] |

## 6. Before you PR

- local gates green (the four from `sync-validate.sh` — [[tutorials-first-change]], step 3)
- `RZ/` commit prefix, issue reference
- if you added coupling across components, it must be intended and documented
  ([[explanation-architecture]], boundaries)

<!-- v2 -->
