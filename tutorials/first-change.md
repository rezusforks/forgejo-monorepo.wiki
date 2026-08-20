# Tutorial — make your first change

**Goal:** land one small feature end-to-end, exercising every gate the distribution has: branch → additive
change → local validation → PR → dev image → production rollout. You will see the whole loop once, so later
how-to guides make sense.

This repo follows the branch-based workflow: **nothing lands on `rezus/forgejo-16` except merges — from the
daily sync, from your green PR, or from a conflict-resolution PR.** The release branch is always buildable.

## 1. Pick where the change belongs

Before writing code, classify it — this is the most important step in the whole tutorial. Use the table from
[[how-to/add-a-feature]]; the short version:

| Your change | Goes in | Conflicts with upstream? |
|---|---|---|
| Server behavior | upstream files | **yes — needs a signature; avoid if an additive option exists** |
| CLI command / API client surface | `staging/src/forgejo.org/fj` or `client-go` | never |
| Deployment values | `charts/forgejo.rezuscloud/` or GitOps values | never |
| Sync/maintenance logic | GitOps repo (fork def / engine) | never |

For this tutorial we add a **new `fj` subcommand** (the additive path — the common case).

## 2. Branch, change, generate

```console
git switch -c rz/my-first-change origin/rezus/forgejo-16
```

Most client-facing surface is **generated from the swagger template**. If your command wraps a new/existing
API route, extend `templates/swagger/v1_json.tmpl` semantics by regenerating (the generator lives in the
client-go staging module):

```console
# regen SDK + CLI commands + integration tests from the swagger template
(cd staging/src/forgejo.org/client-go && \
   go run ./gen -spec spec/swagger.json -out . \
     -cli-out ../fj/pkg/cmd/ -test-out ../fj/tests/integration/)
```

If you're adding pure client logic, write it directly in `staging/src/forgejo.org/fj/pkg/...` — a new package
if it's a new area, an existing one if it extends one. Check first: **does something equivalent already
exist?** Extending beats adding (see [[explanation/design-principles]]).

## 3. Validate locally (mirror the merge gates)

The exact checks `sync-validate.sh` runs after merges — run them now, locally:

```console
(cd staging/src/forgejo.org/client-go && go build ./...)
(cd staging/src/forgejo.org/fj && go build ./...)
go build -o /dev/null ./cmd/fj          # -o /dev/null: a root ./fj binary collides with the module path
(cd staging/src/forgejo.org/fj && go test ./...)
```

And keep the tree clean — generated output that differs from what the merge would produce is drift:

```console
git status --short                      # nothing unexpected, no hand-edited generated files
```

## 4. Commit and PR

Maintenance convention: `RZ/` subject prefix on commits that touch the delta (the sync machinery and audits
greps it — see [[reference/maintenance]]).

```console
git add -A && git commit -m "RZ/fj: add <what> (#<issue>)"
git push -u origin rz/my-first-change
```

Open the PR against `rezus/forgejo-16`. PR validation (build + codegen + integration) runs **centrally in the
fork-maintenance workflow**, not in per-repo CI — the fork repo keeps only tag-triggered release logic. The
review is adversarial (pillar-based); green CI is a precondition, not the review.

## 5. Watch the rollout happen

Once merged onto `rezus/forgejo-16`:

```mermaid
flowchart LR
    M[merge to rezus/forgejo-16] --> D[dev-build.yml]
    D -->|builds| IMG[''ghcr.io/rezuscloud/forgejo:16.0.2-dev.NNNNNN''<br/>+ dev-16, dev, dev-&lt;sha8&gt;]
    IMG --> P[Flux ImagePolicy<br/>picks newest NNNNNN]
    P --> F[flux-system commits new digest<br/>into k8s-config/apps/forgejo]
    F --> G[git.rezus.cloud rolls]
```

Verify (typically minutes, ImagePolicy polls at 1m):

```console
gh run watch                       # the dev-build run
kubectl -n forgejo get pod         # the rolled pod, image 16.0.2-dev.NNNNNN
```

You did not cut a version and did not touch a version file — see [[reference/versioning]] for why that is the
point.

## 6. Done — and what you didn't have to do

- no sync logic to write (the mapping table already covers the branch)
- no CI workflow to write (validation is centralized; dev-build/release are generic)
- no version to bump (everything is derived)
- no conflict risk with tomorrow's upstream merge (your change is additive)

Where to go next: [[how-to/add-a-feature]] for the full placement decision tree, including the rare
patch-upstream-file case; [[how-to/keep-the-fork-updated]] for what happens nightly around your change.
