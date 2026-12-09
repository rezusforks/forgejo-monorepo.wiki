# Explanation — design principles

The catalog of patterns that keep this repository free of duplicated ("overposed") and hardcoded logic.
Each principle has an **enforcement mechanism** — something that fails loudly — because a principle without
enforcement is a comment.

## 1. Additive paths over patched files

**Rule:** new capabilities go in paths upstream doesn't have (`staging/`, `cmd/fj/`,
`charts/forgejo-monorepo/`). Upstream files are patched only when there is no additive
option.

**Enforced by:** upstream literally lacks these paths — a merge cannot conflict with them.

**Anti-pattern:** bolting a feature into `routers/` or `services/` because "it's right there". Every patched
upstream file is permanent conflict surface; the count should trend down, never up.

## 2. Signatures protect what merges can drop

**Rule:** when a file must be patched, the delta is pinned by a greppable signature string (the `go.mod`
staging blocks are the live example).

**Enforced by:** `sync-validate.sh` gate 4 — a lost signature fails the merge loudly instead of shipping an
upstream-only tree.

**Corollary:** a patch without a registered signature is *unprotected* — the validator doesn't know it
exists. Adding a patched file = adding a signature row.

## 3. Generate derivable surface; don't write it twice

**Rule:** anything that is a function of something else gets generated. The API client, the CLI command
surface, and the CLI integration tests are generated from `templates/swagger/v1_json.tmpl`.

**Enforced by:** regen runs as a merge gate; drift (generated output differing from what regen produces) is
committed on top of the merge — never hand-edited, never silently divergent.

**Anti-pattern:** hand-writing API plumbing in the CLI. It will drift from the server the first time
upstream touches a route.

## 4. Derive versions; never store them

**Rule:** identity comes from upstream tags (live lookup), channels from build events (run numbers), chart
versions from a convention (app + 2). No file anywhere holds a version to bump.

**Enforced by:** `charts/forgejo-monorepo` — the former home of hand-edited version files — is empty and documented
as a monument. The release workflow *only* derives.

**Anti-pattern:** "just bump the version file this once". Every stored version becomes a second source of
truth that will disagree with the tags.

## 5. Data over code (rows, entries, labels)

**Rule:** variation is declared, not scripted.

- sync targets → mapping-table rows (`ROWS`)
- our delta → signature entries + build list (`sync-validate.sh`)
- CI execution → standard `runs-on` labels resolved by whatever runner fleet the instance provides

**Enforced by:** the workflows contain zero branch names or version literals in their logic — the branch
name *is* data, parsed where needed (dev-build derives the line from it).

**Anti-pattern:** an `if <branch>` in a workflow, or a version pinned in a script. New release line, new
signature, new runner platform = new data.

## 6. Drop-in vendoring (structural identity)

**Rule:** the vendored chart is upstream forgejo-helm, differing only in three declared deltas (image repo,
appVersion, chart version). Rezuscloud behavior lives in the overlay and consumer values.

**Enforced by:** `the vendor-bump workflow (chart)` re-applies exactly the three deltas; `REZUSCLOUD.md` and
`values-rc-testing.yaml` are preserved across re-vendors. A hand-edited vendored file is invisible to the
script and dies at the next re-vendor.

## 7. One-way boundaries

**Rule:** dependencies point one way, ever. Server ⊄ staging; staging ⊄ server internals; CLI consumes
client-go; the chart consumes the image; the workflows publish, they never deploy.

**Enforced by:** the import graph itself (separate modules, `replace`-wired) and the build matrix — `cmd/fj`
building from the root module *proves* the wiring; the server build proves the absence of staging imports.

**Anti-pattern:** "the CLI needs this one internal helper" — either it's in the client API (then generate
it) or it's server-private (then the CLI doesn't need it).

## 8. One story, one place

**Rule:** each fact has exactly one canonical location; everything else links. In this repo: the staging
rules are `staging/README.md`; the chart contract is `REZUSCLOUD.md`; the sync commentary lives in the
`sync.yml` header; the version model is [[reference-versioning]] here.

**Enforced by:** this wiki *points* rather than copies, and reviews reject second copies of anything.

**Anti-pattern:** restating a rule "for convenience" in a second file — the copies fork, then they disagree,
then someone debugs the disagreement.

## 9. Consolidate before creating

**Rule:** before adding a component, command, config file, or wiki page — check for an equivalent to extend
([[how-to-add-a-feature]], step 0).

**Enforced by:** review; the additive layout keeps extension cheap, so there's rarely an excuse to create.

## 10. Fork-side by default; upstream only on demand

**Rule:** a fix for an upstream project's bug lands on our fork. Issues, PRs
and patches go to this repository. An upstream PR is opened only when the owner
explicitly asks for upstream work — never independently.

**Enforced by:** review, and the `fork-maintenance` skill's contribution rule
(canonical home, `skills/fork-maintenance/SKILL.md` — this page links, per
principle 8, it does not restate the machinery).

**Anti-pattern:** the "upstream first" reflex — patch upstream, then carry a
fork-side twin while its PR waits for a maintainer. It creates a dependency we
can't merge: unmerged the upstream PR changes nothing for us (we carry the delta
regardless); merged it arrives on upstream's own release line through the sync
chain anyway. Meanwhile it spends maintainer attention we did not ask for.

---

These ten are the review vocabulary: when a diff adds a hardcoded branch name, a stored version, a copied
block, or a second implementation of an existing export — one of these principles names the smell.
