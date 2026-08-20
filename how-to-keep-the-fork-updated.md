# How-to — keep the fork updated

**Task:** understand, check, or nudge the daily upstream sync. The sync is autonomous; this page is about
operating it, not running it by hand. The model behind it: [[explanation-sync-model]].

## What runs, when

`.github/workflows/sync.yml` — daily at 03:00 UTC, or manually from the Actions tab (`workflow_dispatch`).
It walks the mapping table — the `ROWS` env, one row per tracked upstream line:

```text
v<major>.0/forgejo    rezus/forgejo-<major>
```

— and restores the invariant `ours ⊇ theirs` per row. The table is the only fork-specific datum in the
workflow; adding or retiring a release line is a row edit, never a script change.

## Check the outcome

Every run ends in exactly one of four states:

| State | How to see it | What it means | Action |
|---|---|---|---|
| no-op | run log: `⊇ holds — no-op` | upstream hasn't moved | none |
| merged + pushed | run log: `pushed — invariant restored` | upstream advanced, validation green | none (dev-build fired) |
| **conflict PR** | PR on the repo labeled `needs-conflict-resolution` | upstream touched files our delta touches | [[how-to-resolve-a-sync-conflict]] |
| validation red | run log: `validation failed`; **nothing pushed** | merge broke a gate (build/signature) | read the failing gate; usually resolves next run or needs a fix PR |

```console
gh run list --workflow sync --limit 5
gh run view <id> --log | grep -E 'row:|holds|merged|pushed|conflicts|error'
```

## Trigger a sync out of band

Upstream shipped something you want *now* (security fix, feature you depend on):

1. Actions tab → **sync** → *Run workflow* (or `gh workflow run sync.yml`).
2. Watch as above. Concurrency is serialized (`group: sync`), so an in-flight run finishes first.

Do **not** merge upstream by hand — a manual merge bypasses nothing the workflow does, but produces a commit
the table didn't ask for and confuses audits (the `RZ/`-grep assumes maintenance commits come from the
machinery).

## After a successful sync

Nothing to do — but know what happened:

- `dev-build.yml` fired on the push and published a new dev-channel image
- if the swagger template changed, the SDK/CLI regen rode on top as a separate
  `RZ/sync: post-merge regen` commit — expected, not drift

## If sync stays red across runs

A red sync freezes our branch at the last green state — by design; it never pushes broken code. Investigate
the failing gate in `.github/fork/sync-validate.sh` order:

1. **SDK regen** — usually a generator/env flake; re-run first
2. **builds** — upstream API broke our staging code → open a fix PR (additive path), then re-run sync
3. **signatures** — a lost signature means the merge dropped our delta; treat it as
   [[how-to-resolve-a-sync-conflict]]

## Add a new upstream line (major upgrade)

When upstream cuts a new major, the change is a **row operation**, not a rebase:

1. add the row to `ROWS`: `v<new-major>.0/forgejo rezus/forgejo-<new-major>`
2. bootstrap the new branch: branch from upstream's line + one merge of the old release branch
3. move the repo default branch to it; dev-build/release pick it up (they derive from the branch name)
4. delete the old row when the line retires

The old line keeps syncing until its row is deleted — run both majors in parallel during transition.
