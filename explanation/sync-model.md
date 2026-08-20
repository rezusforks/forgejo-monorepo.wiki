# Explanation — the sync model

How the fork stays current with upstream while its release branch stays functional, and why the model looks
the way it does. Procedures: [[how-to/keep-the-fork-updated]], [[how-to/resolve-a-sync-conflict]]. The
concrete machinery: [[reference/maintenance]].

## The mapping table

Fork maintenance is a **mapping table**. Each row maps one upstream ref to one of ours:

```text
theirs                ours
v16.0/forgejo    →    rezus/forgejo-16
```

The invariant per row: **`ours ⊇ theirs`** — all their work plus all ours, history intact. Sync *restores*
the invariant when their side moves; everything else (release identity, conflict handling, upgrades) is
defined in terms of rows. The table is *data*: it lives in the GitOps fork definition and, for the
self-hosted transport, in `sync.yml`'s `ROWS` env.

Why a table and not a script? Because a table is auditable (one row = one release line = one branch), and
operations on it compose: a major upgrade is *add a row*, retirement is *delete a row*. No script has
branch names hardcoded in its logic — only in its data.

## Merge, not rebase

The engine **merges** upstream into our branch (`--no-ff`, never rewrites history). Consequences:

- our SHA lineage never changes → tags, digests, audits stay valid forever
- conflicts are localized 3-way regions (base/ours/theirs), resolved in the open, in a PR
- "what's different vs upstream" is answerable structurally:
  `git log v16.0.2..rezus/forgejo-16 --grep '^RZ/'` — provenance, not version numbers

The alternative — rebasing our delta onto upstream — would mint new SHAs for every sync (breaking the
addressable `dev-<sha8>` channel and the digest-committed GitOps trail) and would turn every conflict into a
full re-application of the delta.

## One model, two transports

The same table can be executed by different runners:

| Transport | Used by | Where the logic lives |
|---|---|---|
| **engine** | dapr, signoz, llama-cpp | shared scripts in the GitOps `platform/fork-maintenance` (CronJob) |
| **self-hosted** | this fork | `sync.yml` in the fork repo itself |

Forgejo self-hosts because the fork repo *is* the GitHub-side unit that must push to itself (sync + dev-build
chaining off one push event, PAT-triggered builds). The engine declines mapping defs for self-hosted rows —
there is exactly one executor per row, and the definition remains the shared source of truth either way.

## What the green run proves

A pushed sync commit has passed, in order:

1. the merge was clean (else: conflict PR, nothing pushed)
2. the swagger-derived SDK/CLI regen is consistent (generated output may ride the merge — drift is committed,
   not discarded)
3. all three builds compile (client-go, fj, root cmd/fj)
4. every patch signature survived (else: the merge dropped our delta — loud failure)

Then `dev-build.yml` builds the image and Flux rolls it. **The green run is the review** for mechanical
syncs; humans (or agents) enter the loop only via conflict PRs. That is the load-bearing trade: autonomy for
mechanical work, mandatory PR + validation for anything semantic.

## Release rule: identity flows from them

Versions: identity is *theirs* (`16.0.2` — discovered live from upstream tags), only an ordinal is *ours*
(`-rezus.N`, cut deliberately, never by a scheduled run). See [[reference/versioning]] for the tag grammar.
The design intent: a Rezuscloud build of upstream `16.0.2` should be comparable to upstream `16.0.2` by every
tool that understands versions — semver build metadata is the only place our existence is recorded.

## Failure containment

- **bad merge can't ship**: validation gates precede every push; red = frozen at last green, retried idempotently
- **conflicts can't block forever**: they surface as ONE PR per row with the marker state committed — a
  well-defined artifact to resolve, not a stuck cron
- **a bad major can't touch prod**: lines are independent branches+rows; `rezus/forgejo-17` bootstrap is an
  add-row operation while `rezus/forgejo-16` keeps syncing
