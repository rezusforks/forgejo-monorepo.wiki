# Tutorial — make your first change

**Goal:** land one small feature end-to-end, exercising every gate the repository has: branch → additive
change → local validation → PR → published artifact. You will see the whole loop once, so later how-to
guides make sense.

The repo follows a branch-based rule: **nothing lands on the release branch except merges** — from the daily
sync, from your green PR, or from a conflict-resolution PR. The release branch is always buildable.

## 1. Pick where the change belongs

Before writing code, classify it — the most important step in this tutorial. The full tree is in
[[how-to-add-a-feature]]; the short version:

| Your change | Goes in | Conflicts with upstream? |
|---|---|---|
| Server behavior | upstream files | **yes — needs a signature; avoid if an additive option exists** |
| CLI command / API client surface | `staging/src/forgejo.org/fj` or `client-go` | never |
| Chart defaults / distribution docs | `charts/forgejo-monorepo/` | never |
| Sync/build maintenance logic | `.github/workflows/`, `.github/fork/` | never |

For this tutorial we add a **new `fj` subcommand** (the additive path — the common case).

## 2. Branch, change, generate

```console
git switch -c rz/my-first-change origin/HEAD
```

Most client-facing surface is **generated from the swagger template**. If your command wraps an API route,
describe it in the descriptor and regenerate — the full procedure, with the test that generates with it and
the check list that follows, is [[how-to-expose-an-api-feature-in-fj]]; the generator lives in the
client-go staging module:

```console
# regen SDK + CLI commands + integration tests from the swagger template
(cd staging/src/forgejo.org/client-go && \
   go run ./gen -spec spec/swagger.json -out . \
     -cli-out ../fj/pkg/cmd/ -test-out ../fj/tests/integration/)
```

If you're adding pure client logic, write it directly in `staging/src/forgejo.org/fj/pkg/...` — a new package
if it's a new area, an existing one if it extends one. Check first: **does something equivalent already
exist?** Extending beats adding ([[explanation-design-principles]]).

## 3. Validate locally (mirror the merge gates)

The exact checks `sync-validate.sh` runs after merges — run them now:

```console
(cd staging/src/forgejo.org/client-go && go build ./...)
(cd staging/src/forgejo.org/fj && go build ./...)
go build -o /dev/null ./cmd/fj          # -o /dev/null: a root ./fj binary collides with the module path
(cd staging/src/forgejo.org/fj && go test ./...)
git status --short                      # clean tree; no hand-edited generated files
```

## 4. Commit and PR

Maintenance convention: `RZ/` subject prefix on commits that touch the delta (audits grep it).

```console
git add -A && git commit -m "RZ/fj: add <what> (#<issue>)"
git push -u origin rz/my-first-change
```

Open the PR against the release branch. This repo deliberately carries **no per-PR CI** — the workflow files
are generic (sync, dev-build, release) and validation is what you ran in step 3 plus the merge gates. Green
local gates + review land the PR.

## 5. Watch the artifact appear

Once merged onto the release branch:

```mermaid
flowchart LR
    M[merge to release branch] --> D[dev-build.yml]
    D -->|builds| IMG["image: X.Y.Z-dev.NNNNNN (immutable)<br/>X.Y.Z-dev-sha8 (addressable)<br/>dev-major / dev (mutable)"]
```

Verify:

```console
gh run watch                       # the dev-build run publishing the image
```

The version comes from the upstream-identity grammar — identity from the upstream line, only the build
number from us ([[reference-versioning]]). You did not cut a version and did not touch a version file; that
is the point.

## 6. Done — and what you didn't have to do

- no sync logic to write (the mapping table already covers the branch)
- no CI workflow to write (the three workflows are generic)
- no version to bump (everything is derived)
- no conflict risk with tomorrow's upstream merge (your change is additive)

Where to go next: [[how-to-add-a-feature]] for the full placement decision tree, including the rare
patch-upstream-file case; [[how-to-keep-the-fork-updated]] for what happens nightly around your change.
