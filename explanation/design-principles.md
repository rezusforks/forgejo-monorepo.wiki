# Explanation — design principles

The catalog of patterns that keep this distribution free of duplicated ("overposed") and hardcoded logic.
Each principle has an **enforcement mechanism** — something that fails loudly — because a principle without
enforcement is a comment. This is the page the adversarial review reasons from.

## 1. Additive paths over patched files

**Rule:** new capabilities go in paths upstream doesn't have (`staging/`, `cmd/fj/`,
`charts/forgejo.rezuscloud/`, `docs/arch/`). Upstream files are patched only when there is no additive
option.

**Enforced by:** upstream literally lacks these paths — a merge cannot conflict with them.
`additive_paths` in the fork definition makes the set explicit and auditable.

**Anti-pattern:** bolting a feature into `routers/` or `services/` because "it's right there". Every patched
upstream file is permanent conflict surface; the count should trend down, never up.

## 2. Signatures protect what merges can drop

**Rule:** when a file must be patched, the delta is pinned by a greppable signature string (the `go.mod`
staging `replace` lines are the live example).

**Enforced by:** `sync-validate.sh` gate 4 — a lost signature fails the merge loudly instead of shipping an
upstream-only tree.

**Corollary:** a patch without a registered signature is *unprotected* — the validator doesn't know it
exists. Adding a patched file = adding a signature row (fork definition + validator).

## 3. Generate derivable surface; don't write it twice

**Rule:** anything that is a function of something else gets generated. The API client, the CLI command
surface, and the CLI integration tests are generated from `templates/swagger/v1_json.tmpl`.

**Enforced by:** regen runs as a merge gate; drift (generated output differing from what regen produces) is
committed on top of the merge — never hand-edited, never silently divergent.

**Anti-pattern:** hand-writing API plumbing in the CLI. It will drift from the server the first time upstream
touches a route.

## 4. Derive versions; never store them

**Rule:** identity comes from upstream tags (live lookup), channels from build events (run numbers), chart
versions from a convention (N+2). No file anywhere holds a version to bump.

**Enforced by:** `distributions/` — the former home of hand-edited version `.env` files — is empty and
documented as a monument. The release workflow *only* derives.

**Anti-pattern:** "just bump the version file this once". Every stored version number becomes a second source
of truth that will disagree with the tags.

## 5. Data over code (rows, entries, labels)

**Rule:** variation is declared, not scripted.

- sync targets → mapping-table rows (`forks/forgejo.yaml` + `ROWS`)
- runners/platforms → `var.runners` entries + labels ([[reference/runners]])
- per-fork validation → typed checks in the fork definition, dispatched by a shared validator

**Enforced by:** the engine/scripts contain zero fork-specific branches; `sync-fork.sh forgejo` *declines*
rather than special-casing.

**Anti-pattern:** an `if forgejo` in a shared script, or a fifth copy of a sync workflow. New fork, new
platform, new runner = new data row.

## 6. Drop-in vendoring (structural identity)

**Rule:** the vendored chart is upstream forgejo-helm, differing only in three declared deltas (image repo,
appVersion, chart version). Rezuscloud behavior lives in the overlay and GitOps values.

**Enforced by:** `hack/sync-forgejo-chart.sh` re-applies exactly the three deltas; `REZUSCLOUD.md` and
`values-rc-testing.yaml` are preserved across re-vendors. A hand-edited vendored file is invisible to the
script and dies at the next re-vendor.

## 7. One-way boundaries

**Rule:** dependencies point one way, ever. Server ⊄ staging; staging ⊄ server internals; CLI consumes
client-go; deployment consumes artifacts; maintenance declares, transports execute.

**Enforced by:** the import graph itself (separate modules, `replace`-wired) and the build matrix — `cmd/fj`
building from the root module *proves* the wiring; the server build proves the absence of staging imports.

**Anti-pattern:** "the CLI needs this one internal helper" — either it's in the client API (then generate it)
or it's server-private (then the CLI doesn't need it).

## 8. One story, one place

**Rule:** each fact has exactly one canonical location; everything else links. In this repo: the canonical
fork definition is `forks/forgejo.yaml`; the staging rules are `staging/README.md`; the chart contract is
`REZUSCLOUD.md`; the version model is [[reference/versioning]] here.

**Enforced by:** this wiki *points* rather than copies; the drift guard (`check-drift.sh`) keeps engine
templates byte-identical to live scripts; reviews reject second copies of anything.

**Anti-pattern:** restating a rule "for convenience" in a second file — the copies fork, then they disagree,
then someone debugs the disagreement. This page is a catalog of principles; their concrete instantiations
live in the files above.

## 9. Consolidate before creating

**Rule:** before adding a component, command, config file, or wiki page — check for an equivalent to extend
([[how-to/add-a-feature]], step 0).

**Enforced by:** review (Design Intent pillar checks for duplicated functionality via the code graph); the
additive layout keeps extension cheap, so there's rarely an excuse to create.

---

These nine are the review vocabulary: when a diff adds a hardcoded branch name, a stored version, a copied
block, or a second implementation of an existing export — one of these principles names the smell.
