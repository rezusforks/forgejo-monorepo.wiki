# How-to — resolve a sync conflict

**Task:** resolve a `needs-conflict-resolution` PR opened by the sync workflow. These appear when upstream
changed the same regions our delta touches. The resolution lands **in the PR** — never directly on the
release branch.

## 1. Read what you're resolving

The conflict branch is `conflict/<theirs-with-dashes>-<date>` (e.g. `conflict/v<major>.0-forgejo-<date>`),
based on the release branch, and contains a merge commit **concluded with conflict markers**. Each marker
region is a 3-way choice:

```text
<<<<<<< HEAD            ← ours (the rezus intent lives here)
our side
||||||| merged common ancestors
base
>>>>>>> upstream/v<major>.0/forgejo
their side
```

```console
gh pr list --label needs-conflict-resolution
git fetch origin && git switch -c resolve conflict/<theirs>-<date>
git diff --name-only --diff-filter=U          # unresolved files
```

## 2. Resolve each region

Decision rule, in order:

1. **Theirs is a superset of ours** (they absorbed our idea upstream, or refactored around it) → take theirs,
   keep only what still differs.
2. **Ours is additive intent** (our signatures: the `go.mod` staging blocks; overlay files) → keep ours,
   adapt to their refactor.
3. **Semantic conflict** (upstream changed an API our patch depends on) → mechanical merge is not enough;
   adapt our side to their new API.

Our delta is deliberately tiny — in practice conflicts cluster in `go.mod` and the swagger template.

## 3. Prove the resolution

Run the same gates the sync would have run — non-negotiable, because a bad resolution here is exactly as
dangerous as a bad merge:

```console
bash .github/fork/sync-validate.sh $(git merge-base HEAD origin/HEAD)
```

All four gates: SDK regen (if swagger changed), `go mod tidy`, the three builds, signatures intact. Plus
your own tests for any semantic adaptation.

## 4. Land it

```console
git add -A && git commit -m "RZ/sync: resolve <theirs> (keep staging wiring, adopt upstream <area>)"
git push
gh pr comment <n> --body "resolved: <per-region decisions>"
gh pr merge <n> --merge
```

Merging the PR restores `ours ⊇ theirs` — the next sync run sees the invariant hold and no-ops.

## 5. Verify the loop closes

```console
gh workflow run sync.yml && gh run watch
# expect: ⊇ holds — no-op
```

## What NOT to do

- **Don't rebase the conflict branch** — the merge commit is the unit of resolution; rebasing rewrites
  history the sync machinery reasons about.
- **Don't resolve by deleting our markers wholesale** — a signature loss is caught by validation, but an
  intent loss is caught only by review. State per-region decisions in the PR.
- **Don't force-push the release branch** — cardinal rule; it has no exceptions here.
