# Explanation — the sync model

How the fork stays current with upstream while its release branch stays functional, and why the model looks
the way it does. Procedures: [[how-to/keep-the-fork-updated]], [[how-to/resolve-a-sync-conflict]]. The
concrete machinery: [[reference/workflows]].

## The mapping table

Fork maintenance is a **mapping table**. Each row maps one upstream ref to one of ours:

```text
theirs                ours
v<major>.0/forgejo    →    rezus/forgejo-<major>
```

The invariant per row: **`ours ⊇ theirs`** — all their work plus all ours, history intact. Sync *restores*
the invariant when their side moves; everything else (release identity, conflict handling, upgrades) is
defined in terms of rows.

Why a table and not a script? Because a table is auditable (one row = one release line = one branch) and
its operations compose: a major upgrade is *add a row*, retirement is *delete a row*, a transition period
is *both rows live*. No script has branch names hardcoded in its logic — only in its data. The current
lines are readable from `ROWS` in `sync.yml` at any time; the documentation deliberately never states them.

## Merge, not rebase

The sync **merges** upstream into our branch (`--no-ff`, never rewrites history). Consequences:

- our SHA lineage never changes → tags, digests, audits stay valid forever
- conflicts are localized 3-way regions (base/ours/theirs), resolved in the open, in a PR
- "what's different vs upstream" is answerable structurally:
  `git log vX.Y.Z..<release-branch> --grep '^RZ/'` — provenance, not version numbers

The alternative — rebasing our delta onto upstream — would mint new SHAs every sync (breaking the
addressable `dev-<sha8>` channel) and turn every conflict into a full re-application of the delta.

## Generic workflow, fork as data

`sync.yml` is written once, for any fork following this pattern: the walk, the four outcomes, the conflict
protocol, the release discipline are all universal. The only fork-specific content in the whole maintenance
system is data: the `ROWS` table (which lines we track) and the `SIGNATURES`/build list in
`sync-validate.sh` (what our delta is). Change *what* we maintain → edit data. Change *how* maintenance
works → edit the workflow once, for every line at once.

## What the green run proves

A pushed sync commit has passed, in order:

1. the merge was clean (else: conflict PR, nothing pushed)
2. the swagger-derived SDK/CLI regen is consistent (generated output may ride the merge — drift is
   committed, not discarded)
3. all three builds compile (client-go, fj, root cmd/fj)
4. every patch signature survived (else: the merge dropped our delta — loud failure)

Then `dev-build.yml` publishes the image. **The green run is the review** for mechanical syncs; humans and
agents enter the loop only via conflict PRs. That is the load-bearing trade: autonomy for mechanical work,
mandatory validation for anything semantic.

## Release rule: identity flows from them

Versions: identity is *theirs* (the upstream version — discovered live from upstream tags), only an ordinal
is *ours* (`-rezus.N`, cut deliberately, never by a scheduled run). See [[reference/versioning]]. The
design intent: a Rezuscloud build of upstream `X.Y.Z` should be comparable to upstream `X.Y.Z` by every
tool that understands versions — semver build metadata is the only place our existence is recorded.

## Failure containment

- **a bad merge can't ship**: validation gates precede every push; red = frozen at last green, retried
  idempotently
- **conflicts can't block forever**: they surface as ONE PR per row with the marker state committed — a
  well-defined artifact to resolve, not a stuck cron
- **a bad major can't touch the running line**: lines are independent branches+rows; a new major's
  bootstrap is an add-row operation while the old line keeps syncing
