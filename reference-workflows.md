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

## `release.yml` — the stable channel

Tag `v*-rezus.*` (or dispatch with a version input) → server image + `fj` binary + chart, all derived from
the tag ([[how-to-cut-a-release]]). **No per-PR CI lives in this repo** — validation is the merge gates
plus local checks before PR.

## Runners and platforms (the interface, not the fleet)

Jobs in these workflows declare standard `runs-on` labels (`ubuntu-latest`). Where those labels resolve is
a property of the hosting instance's runner fleet — registered per instance, outside this repo. The design
contract this repo maintains:

- **nothing pins a specific runner, host, or platform** — jobs use standard labels
- **images are multi-arch** (`amd64`+`arm64`), so consumers on either architecture are served
- adding a new execution platform (new OS, accelerator, arch) requires **zero changes here**: runners
  advertising new labels register on the instance side; workflow jobs opt in by label if ever needed

That agnosticism is deliberate — see [[explanation-design-principles]] (data over code).
