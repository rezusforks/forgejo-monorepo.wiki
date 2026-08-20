# Reference — workflows

The repository's entire automation: three workflows + one validation script. Everything else in `.github/`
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

Every PR (+ pushes to `rezus/forgejo`) runs the `fj` CLI integration suite against a **throwaway vanilla Forgejo
container** (upstream image at the current upstream patch of the tracked line — 16.0.3 since upstream dropped the 16.0.2 registry tag on 2026-08-20, fork #84) started fresh per run — an ephemeral instance lets the suite exercise
read **and** write commands (create issue/PR/release/tag, comment, merge, delete) with zero risk to real servers. The
fork's server code is byte-identical upstream, so this validates the staging modules (`client-go` SDK + `fj`) against the
real API surface. Timeout 20 min.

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
