# How-to — keep the fork updated

**Task:** understand, check, or nudge the daily upstream sync. The sync is autonomous; this page is about
operating it, not running it by hand. The model behind it: [[explanation-sync-model]].

## What runs, when

The sync is **event-driven, in two halves**:

1. `.github/workflows/upstream-mirror.yml` (every 6 h, or manual) mirrors Codeberg's release lines
   into this repo's `v<major>.0/forgejo` branches. When a mirror branch moves, a push webhook wakes
   the **fork-maintenance engine** (harmostes); when upstream is static, no event fires — a weekly
   dead-man's-switch run bounds the drift if the webhook ever breaks silently.
2. Each fork-maintenance **walk** restores the invariant `ours ⊇ theirs` per tracked row
   (`v<major>.0/forgejo` → `rezus/forgejo-<major>`), then merges the **delta trunk** (`rezus/dev`)
   into the line (`RZ/sync: merge trunk …`) with the same gates — so fork-side work reaches every
   major without being re-done per line. The row table lives in the engine's fork definition;
   adding or retiring a release line is a row edit, never a script change.

Sync work is [[how-to-resolve-a-sync-conflict]] and the `fork-maintenance` skill's domain — load that
skill before touching anything the machinery owns.

## Check the outcome

Every walk ends in exactly one of four states:

| State | How to see it | What it means | Action |
|---|---|---|---|
| no-op | walk log: `⊇ holds — no-op` | upstream hasn't moved | none |
| merged + pushed | walk log: `pushed — invariant restored` | upstream advanced and/or the trunk moved, validation green | none (dev-build fired) |
| **conflict branch** | `conflict/<theirs>-<date>` or `conflict/trunk-rezus-<line>` on the repo | upstream or the trunk touched files our delta touches — the walk parks the merge there | [[how-to-resolve-a-sync-conflict]] (and the `fork-maintenance` skill) |
| validation red | walk log: `validation failed`; **nothing pushed** | the merge broke a gate (build/signature) | read the failing gate; usually resolves next run or needs a fix PR |

The walk log is the fork-maintenance engine's (harmostes side), not a GitHub Actions run — read it with
the `harmostes` skill's query commands. The repo-side evidence is the pushed `RZ/sync:` commits and the
parked `conflict/` branches.

## Trigger a sync out of band

Upstream shipped something you want *now* (security fix, feature you depend on):

1. Actions tab → **upstream-mirror** → *Run workflow* (or `gh workflow run upstream-mirror.yml`); when
   a mirror branch moves, the webhook wakes the engine — or dispatch the walk directly on the
   harmostes side.
2. Watch as above. Walks are serialized, so an in-flight walk finishes first.

Do **not** merge upstream by hand — a manual merge bypasses nothing the workflow does, but produces a commit
the table didn't ask for and confuses audits (the `RZ/`-grep assumes maintenance commits come from the
machinery).

## After a successful sync

Nothing to do — but know what happened:

- `dev-build.yml` fired on the push and published a new dev-channel image
- the trunk reached the line as a `RZ/sync: merge trunk rezus/dev into rezus/forgejo-<major>` commit —
  fork-side work (PRs merged to `rezus/dev`) rides every walk from now on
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
