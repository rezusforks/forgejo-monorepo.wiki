# How-to — keep the fork updated

**Task:** understand, check, or nudge the daily upstream sync. The sync is autonomous; this page is about
operating it, not running it by hand. The model behind it: [[explanation/sync-model]].

## What runs, when

`.github/workflows/sync.yml` in the fork repo — daily at 03:00 UTC, or manually from the Actions tab
(`workflow_dispatch`). It walks the mapping table (`v16.0/forgejo → rezus/forgejo-16`, defined in `ROWS` and
mirrored in the GitOps fork definition) and restores the invariant `ours ⊇ theirs` per row.

## Check today's outcome

Every run ends in exactly one of four states:

| State | How to see it | What it means | Action |
|---|---|---|---|
| no-op | run log: `⊇ holds — no-op` | upstream hasn't moved | none |
| merged + pushed | run log: `pushed — invariant restored`; dev-build fired | upstream advanced, validation green | none (prod rolls automatically) |
| **conflict PR** | PR on the fork labeled `needs-conflict-resolution` | upstream touched files our delta touches | [[how-to/resolve-a-sync-conflict]] |
| validation red | run log: `validation failed`; **nothing pushed** | merge broke a gate (build/signature) | read the failing gate; usually resolves next run or needs a fix PR |

```console
gh run list --workflow sync --limit 5
gh run view <id> --log | grep -E 'row:|holds|merged|pushed|conflicts|error'
```

## Trigger a sync out of band

Upstream shipped something you want *now* (security fix, feature you depend on):

1. Actions tab → **sync** → *Run workflow* (or `gh workflow run sync.yml`).
2. Watch as above. Concurrency is serialized (`group: sync`), so an in-flight run finishes first.

Do **not** merge upstream by hand — a manual merge skips nothing the workflow does, but produces a commit the
table didn't ask for and confuses audits (`RZ/`-grep assumes maintenance commits come from the machinery).

## After a successful sync

Nothing to do — but know what happened:

- `dev-build.yml` fired on the push and built a new `16.0.2-dev.NNNNNN` image
- Flux picked it up and rolled `git.rezus.cloud` (see [[reference/versioning]], dev channel)
- if the swagger template changed, the SDK/CLI regen rode on top as a separate
  `RZ/sync: post-merge regen` commit — expected, not drift

## If sync stays red across runs

A red sync blocks *nothing* upstream (their branch moves on) but freezes our branch at the last green state —
by design. Investigate the failing gate in `.github/fork/sync-validate.sh` order:

1. **SDK regen** — usually a generator/env flake; re-run first
2. **builds** — upstream API broke our staging code → open a fix PR (additive path), then re-run sync
3. **signatures** — see [[reference/maintenance]]; a lost signature means the merge dropped our delta — this is
   a conflict-shaped problem, treat it as [[how-to/resolve-a-sync-conflict]]

## Add a new upstream line (major upgrade)

When upstream cuts a major (e.g. `v17.0`), the change is a **row operation** on the mapping table, not a
rebase:

1. add the row (GitOps fork def + `ROWS` in `sync.yml`): `v17.0/forgejo → rezus/forgejo-17`
2. bootstrap `rezus/forgejo-17` from upstream + one merge of `rezus/forgejo-16`
3. switch the GitHub default branch, repoint dev-build/release, bump the ImagePolicy prefix (see
   [[reference/versioning]], the pinned-line note)
4. delete the old row when the line retires

The old line keeps syncing until you delete its row — run both majors in parallel during transition.
