# Reference — versioning

**Model: upstream-identity versioning.** The fork mints no version of its own. Identity is the upstream
version; everything else is provenance. There are no hand-edited version files and no hand-bumped counters
anywhere in the tree (`distributions/` is empty on purpose — its former hand-edited `.env` files are the
cautionary tale that motivated the model).

## Identity and provenance

| Term | Value | Source |
|---|---|---|
| identity | `16.0.2` | upstream release tag on the line (`v16.0.*`), discovered at build time from `codeberg.org` |
| provenance | `+rezus.N` | semver **build metadata** — ignored for precedence and identity |
| release trigger | tag `v16.0.2-rezus.N` | cut **deliberately** (see [[how-to/cut-a-release]]); a daily sync never mints one |

The binary reports `16.0.2` — nothing else.

## Channels

| Channel | Tag pattern | Built by | Purpose | Mutable tags |
|---|---|---|---|---|
| **dev** (continuous) | `16.0.2-dev.NNNNNN` (immutable order tag, zero-padded run number) | `dev-build.yml` on every push to `rezus/forgejo-16` | what production actually runs | `dev-16`, `dev`; addressable `16.0.2-dev-<sha8>` |
| **stable** | `16.0.2-rezus.N` (+ fingerprint `16.0.2-rezus.N-<shortsha>`) | `release.yml` on tag `v*-rezus.*` | deliberate, pinned artifacts | none |
| **chart** | `18.0.2-rezus.N` / `18.0.2-dev…` | release/dev-build packaging | same content, chart **N+2 convention** (upstream forgejo-helm: chart 18.x ships app 16.x) | — |

Zero-padding is load-bearing: fixed-width lexical order == numeric order, which is what lets the Flux
ImagePolicy pick "newest" with a plain alphabetical sort.

## What production runs

Flux `ImagePolicy` `flux-system:forgejo-dev` continuously selects the greatest tag matching
`^16\.0\.2-dev\.(\d{6})$` and digest-commits it into
`k8s-config/apps/forgejo/forgejo-helm-values.yaml` (`image.fullOverride` with the `$imagepolicy` annotation).
Rollback = `git revert` in the GitOps repo (any `16.0.2-dev-<sha8>` is addressable). Switching to a stable
version is the one-line edit in [[how-to/cut-a-release]].

**The release-line prefix (`16.0.2`) is pinned** in the ImagePolicy filter — it moves only in the coordinated
major-transition change (new row in the mapping table, see [[how-to/keep-the-fork-updated]]).

## Version derivation map

```mermaid
flowchart LR
    UP[upstream tags v16.0.*] -->|highest pure vX.Y.Z| DEV[dev-build: 16.0.2-dev.NNNNNN]
    TAG[tag v16.0.2-rezus.N] -->|derive| REL[release: image 16.0.2-rezus.N<br/>VERSION 16.0.2+rezus.N<br/>chart 18.0.2-rezus.N<br/>fingerprint …-shortsha]
    DEV -->|Flux ImagePolicy| PROD[git.rezus.cloud]
```

The rationale (why not fork-branded versions, why merges instead of rebases): [[explanation/sync-model]].
