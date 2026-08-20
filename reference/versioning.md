# Reference — versioning

**Model: upstream-identity versioning.** The fork mints no version of its own. Identity is the upstream
version; everything else is provenance. There are no hand-edited version files and no hand-bumped counters
anywhere in the tree (`distributions/` is empty on purpose — its former hand-edited `.env` files are the
cautionary tale that motivated the model).

All concrete numbers below are placeholders (`X.Y.Z` = the upstream version on the tracked line,
`<major>` = its major); the grammar is line-independent and survives major transitions unchanged.

## Identity and provenance

| Term | Value | Source |
|---|---|---|
| identity | `X.Y.Z` | upstream release tag on the line (`v<major>.0.*`), discovered live at build time |
| provenance | `+rezus.N` | semver **build metadata** — ignored for precedence and identity |
| release trigger | tag `vX.Y.Z-rezus.N` | cut **deliberately** ([[how-to/cut-a-release]]); a daily sync never mints one |

The binary reports `X.Y.Z` — nothing else.

## Channels

| Channel | Tag pattern | Built by | Purpose | Companion tags |
|---|---|---|---|---|
| **dev** (continuous) | `X.Y.Z-dev.NNNNNN` — immutable *order* tag, zero-padded run number | `dev-build.yml` on every push to the release branch | the continuous artifact stream | mutable `dev-<major>`, `dev`; addressable `X.Y.Z-dev-<sha8>` |
| **stable** | `X.Y.Z-rezus.N` (+ fingerprint `X.Y.Z-rezus.N-<shortsha>`) | `release.yml` on tag `v*-rezus.*` | deliberate, pinned artifacts | none |
| **chart** | derived per channel | packaging in both workflows | same content as a chart | chart version = app version **+ 2** (upstream forgejo-helm convention) |

Zero-padding is load-bearing and consumer-agnostic: fixed-width lexical order == numeric order, so *any*
consumer (human, registry UI, automation) can pick "newest" with a plain alphabetical sort — no knowledge of
our build process required.

## Version derivation map

```mermaid
flowchart LR
    UP["upstream tags v&lt;major&gt;.0.*"] -->|"highest pure vX.Y.Z"| DEV["dev-build: X.Y.Z-dev.NNNNNN"]
    TAG["tag vX.Y.Z-rezus.N"] -->|derive| REL["release: image X.Y.Z-rezus.N<br/>VERSION X.Y.Z+rezus.N<br/>chart (X+2).Y.Z-rezus.N<br/>fingerprint …-shortsha"]
```

Neither channel stores anything: dev-build discovers the identity live from upstream tags at every build;
release derives everything from the tag that triggered it. `distributions/` exists only to document that
this used to be done wrong.

## Major transitions

A new upstream major does not change the grammar — it adds a mapping-table row and a new release branch
([[how-to/keep-the-fork-updated]]). Consumers tracking the dev channel match on the release-line prefix
(`X.Y.Z-dev.NNNNNN`), which moves in the same coordinated change.

The rationale (why not fork-branded versions, why merges instead of rebases): [[explanation/sync-model]].
