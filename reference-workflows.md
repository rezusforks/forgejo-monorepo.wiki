# Reference — workflows

The repository's entire automation: five workflows + one validation script. Everything else in `.github/`
is upstream's. The workflows are **generic** — the only fork-specific data in them are the `ROWS` mapping
table (`sync.yml`) and the `SIGNATURES`/build list (`sync-validate.sh`).

## `sync.yml` — daily upstream merge

- **Triggers:** cron `0 3 * * *`, manual dispatch. Concurrency `group: sync`, serialized.
- **Walks the mapping table** (`ROWS` env): for each `theirs → ours` row:
  - invariant holds (`ours ⊇ theirs`) → no-op
  - merge clean → validate → (commit regen output) → **push** (which fires dev-build)
  - conflicts → conclude with markers on `conflict/<theirs>-<date>`, open ONE PR labeled
    `needs-conflict-resolution`
  - validation red → push nothing; retried next run (idempotent)
- **Auth:** `SYNC_TOKEN` PAT — pushes must trigger `dev-build.yml`, which the built-in token wouldn't.

## `.github/fork/sync-validate.sh` — the invariant gates

Runs after every merge, before push. Four gates:

1. **SDK regen** — if `templates/swagger/v1_json.tmpl` changed: strip template syntax, regenerate
   `client-go` + `fj` commands + `fj` integration tests
2. **`go mod tidy`** — replace graph consistent
3. **Builds** — `client-go ./...`, `fj ./...`, root `./cmd/fj` (the `-o /dev/null` dance avoids a binary
   colliding with the module path)
4. **Signatures** — every entry in `SIGNATURES` greps true in its file; a lost signature = the merge dropped
   our delta = fail loudly

## `dev-build.yml` — the dev channel

Push to the release branch → multi-arch image (`amd64`+`arm64`) with the tag set from
[[reference-versioning]]:

- `X.Y.Z-dev.NNNNNN` — immutable order tag (zero-padded run number)
- `X.Y.Z-dev-<sha8>` — addressable
- `dev-<major>`, `dev` — mutable

Identity is discovered live from upstream tags (the branch name supplies the line: `rezus/forgejo-<major>`
→ prefix `v<major>.0.*`). Never cuts releases; stable artifacts stay tag-triggered.

## `ci.yml` — per-PR validation

Every PR, and every push to a trunk line, runs up to three jobs on the self-hosted runner, cheapest first:

| job | what | when |
|---|---|---|
| `scope` | one `git diff` from the PR's merge-base with its base branch (a trunk push: the branch's previous tip; a manual run: always code) decides whether anything but `*.md` changed | always (~5 s) |
| `feature-matrix` | the addon-feature obligation matrix (`.github/fork/features.yaml`) on this checkout — rows may declare `lines:` (generation scoping: upstream absorbs fork endpoints and renames them, so a fork-generation obligation lives only on the lines that carry it; on the trunk/PR checkouts a scoped row checks only when the tree's spec carries one of its ops) | only on code |
| `integration` | the generated layer is current (`regen.sh` drift check) → the hermetic tier (`test-delta.sh`) → the `fj` integration suite against a **container built from this checkout**, started fresh per run | only on code |

A documentation-only change therefore shows `scope: success` with the other two `skipped` — an explicit record instead of ~19 min on the single runner, and never silence (a trigger-level `paths-ignore` would leave no run at all). The ephemeral instance lets the suite exercise read **and** write commands (create issue/PR/release/tag, comment, merge, delete) with zero risk to real servers; the server image comes from the checkout, so the suite validates the staging modules against the fork's own API surface. Timeouts: `scope` 5 min, `feature-matrix` 10, `integration` 45 (the suite takes 12–19 depending on the host). One run per ref: a newer pull-request push cancels the older run; trunk pushes keep their own record.

## `vendored-guards.yml` — vendored-tree rot detection

Three guards over `runner/` (added with the subtree-maintenance milestone, fork PR #100 closing issue #96), one shared severity rule — **RED means something automation should have already fixed; WARN means policy-gated manual action** (the bump matrix: patch=auto, minor=manual, major=evaluation):

- **pristine** — `runner/` must be byte-identical to the upstream archive at `runners/RUNNER_UPSTREAM` (`hack/check-runner-pristine.sh`, `diff -r --strip-trailing-cr`: the repo's `text=auto` EOL normalization is policy, not drift). RED = unaccounted local edits; fix is a mechanical re-sync.
- **govulncheck** — symbol-level CVE scan of the runner module, findings are WARN: the tree is pristine upstream, so the only remedy is a pin bump. Tool failure is never masked as WARN. Baseline at `v12.7.3`: 10 vulnerabilities from 4 modules reach code (go-git, go-billy, moby/go-archive + stdlib paths) — all fixed only in newer upstream releases.
- **lag** — `hack/check-runner-lag.sh`: RED when a patch release in the vendored minor line sat unbumped past a 14-day window (patch bumps are auto); WARN lists upstream minor/major ahead (aggregated to latest per class).

Triggers: PRs/pushes touching `runner/**`, `runners/**`, the guard scripts, or the workflow (pristine+govulncheck+lag); daily cron (lag) and Monday cron (pristine+govulncheck, fresh CVE DB); dispatch with an `only` input for triage.

Ops lessons encoded here: the #90 "byte-identical" proof compared the *working tree* — upstream's own `runner/.gitignore` (`.env`, `forgejo-runner*`, `dist/`, caches) silently swallowed 137 real files at `git add` time, which the guard caught on its first CI run. `the vendor-bump workflow (runner)` now stages with `git add -A -f` (safe: the script rebuilds `runner/` from scratch), and the pristine check documents that dev trees need `git clean -Xd runner/` to match CI.

## `release.yml` — the stable channel

Tag `v*-rezus.*` (or dispatch with a version input) → server image + `fj` binaries + chart + `repo-map.json`, all derived from
the tag ([[how-to-cut-a-release]]). `fj` ships six targets — `fj-{linux,darwin}-{amd64,arm64}.tar.gz`, `fj-windows-{amd64,arm64}.zip`
(windows = zip per upstream forgejo-cli convention), plus `checksums.txt` (sha256 over every archive); matrix parity with upstream
packaging is documented in fork issue #82. `repo-map.json` is the Repository Intelligence Graph (RIG) — a deterministic architecture
graph built from the Go sources by the `repo-map` composite action (llm-wiki); the llm-wiki C4/D2 pipeline consumes it as
its code-derived ground truth. There is no other in-repo architecture-graph generation — the old SCIP
`docs/arch` subsystem was removed with it (fork issue #80, 2026-08-20): RIG builds from sources directly.
**No per-server-PR CI** — upstream code layers are validated by the merge gates plus local checks; `ci.yml`
guards the fork's additive staging modules only.

## Runners and platforms (the interface, not the fleet)

Jobs in these workflows declare standard `runs-on` labels (`ubuntu-latest`). Where those labels resolve is
a property of the hosting instance's runner fleet — registered per instance, outside this repo. The design
contract this repo maintains:

- **nothing pins a specific runner, host, or platform** — jobs use standard labels
- **images are multi-arch** (`amd64`+`arm64`), so consumers on either architecture are served
- adding a new execution platform (new OS, accelerator, arch) requires **zero changes here**: runners
  advertising new labels register on the instance side; workflow jobs opt in by label if ever needed

That agnosticism is deliberate — see [[explanation-design-principles]] (data over code).
