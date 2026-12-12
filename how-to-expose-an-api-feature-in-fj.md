# How-to — expose an API feature in `fj` (the generative pattern)

**Task:** turn an upstream Forgejo API operation into an `fj` command that is proven against a live
instance — without hand-writing a command file or a test. The pattern is a chain of derivations, each
one checked mechanically:

```mermaid
flowchart LR
    T[templates/swagger/v1_json.tmpl] ==>|specstrip| S[client-go/spec/swagger.json]
    S ==>|go run ./gen| SDK[client-go<br/>one SDK method per operationId]
    D[client-go/gen/polish.json<br/>the descriptor] ==>|go run ./gen| C[fj/pkg/cmd/zz_generated_polished.go<br/>the command]
    D ==>|go run ./gen| X[zz_generated_command_test.go<br/>the command's test]
    F[fixtures_test.go<br/>fixture graph] -.->|fields + needs| X
    X ==>|runs on| L[a live Forgejo]
```

The descriptor states only what is specific to the command (which operation, which flags, how to render)
and to its test (which values, which output, which effect). Everything else — flag names, positional
args, which fixture entities the test needs, whether the command is host- or repo-scoped, whether the
test runs on a fresh clone — is **derived**, and a descriptor the pattern cannot carry is **refused at
generation time**, never rendered as a test that asserts nothing.

## 0. The moving parts

| Part | Path | Role |
|---|---|---|
| swagger template | `templates/swagger/v1_json.tmpl` | the server's own API surface; stripped to `client-go/spec/swagger.json` by `.github/fork/specstrip` |
| SDK generator | `client-go/gen/main.go` (`go run ./gen`) | one SDK method per `operationId`; the raw `api` commands; the polished commands; the integration tests |
| descriptor | `client-go/gen/polish.json` | groups → commands → `test` blocks; its `$comment` is the contract |
| fixture graph | `fj/tests/integration/fixtures_test.go` | `fxNeeds` (the entity bitset) and `fixtureSet` (the fields a test may name) |
| rule table | `fxRules` in `client-go/gen/main.go` | path param → fixture field + need, for the API parity suite and the command tests alike |
| spec normalization | `dereferenceAliasDefs` in `client-go/gen/main.go` | bare-`$ref` definitions (upstream's `type Options Base` shape) are chased once, depth-capped, before any def-resolution site sees them — upstream refactors must never teach every site about an alias |
| path-param alias | `repoScopedOp`/`callArgs`/`shorthandFor` + the fxRules table | upstream renames `{owner}/{repo}` to `{username}/{reponame}` on newer paths (v18 projects); the generator recognizes the alias on repo-scoped ops only, and raw SDK commands are fed from the persistent `-r` through `adoptRepoFlag` — a different flag name cannot shadow the `r` shorthand |
| harness | `fj/tests/integration/command_case_test.go` | `runPolishCase`: executes one generated case |
| checks | `.github/fork/regen.sh`, `.github/fork/test-delta.sh`, `ci.yml` | drift, the hermetic tier, the live suite |

## 1. Bring the operation in

The spec and the SDK follow the server: a sync that moves `templates/swagger/v1_json.tmpl` is all it
takes — `bash .github/fork/regen.sh` regenerates the SDK from the stripped spec. A brand-new server
endpoint reaches `fj` the same way once it is in the template. Nothing in this step is hand-written.

## 2. Describe the command

Add a command to a group in `gen/polish.json` (or a group — it is mounted by `NewPolishedCmds()` with no
root edit). The anatomy, all optional unless noted:

- `op` (**required**) — the `operationId`. Its path decides the scope: with `{owner}/{repo}` the command
  resolves a repo (`-r`, flags, or the git remote); without, it resolves only the host.
- `args` — positional args, one per **path** param you want as a positional (`index`, `username`); a
  **query** param may be a positional too (`user search <QUERY>`), bound before the flags.
- `params` — query params as flags; `default` for string flags.
- `consts` — integer query params with fixed values (`page`, `limit`).
- `body` / `bodyConst` — option-struct fields (JSON names) as flags or fixed values; `required` and
  `default` (strings) as on params. `required` renders as ONE mechanism family: cobra's
  required-flagging (the listing, --help's Required Flags section and the one-line usage on a refusal
  all read the same annotation) plus a generated empty-value check for the flag present with an empty
  value — a decision per field, never a client-wide rule, because the server accepts an empty value for
  some required params (contents with an empty filepath lists the repo root). `required` on a bool/int
  field is refused — such a flag always carries a value, so nothing could ever report it missing.
  `extra` on the group mounts hand-written cobra constructors — see step 5.
- `empty` — the line printed when there is nothing to list.
- `row` — one printf per element of an array return; `entries` — the same over a field of a page
  object (`UserSearchResults.data`); `lines` — printf lines for a single-object return, each optionally
  guarded by `unlessEmpty` on a string or date-time field.

Columns are **constrained expressions**: a response field (Go name, or one level into an object field —
`Head.Ref`, `Owner.Login`), a bound arg or flag variable (`index`, `style`), or a render helper from
the allow-list in `polishRenderers` (`statusSymbol`, `stateStr`, `timeStr`, `commitStateStr`,
`optSuffix`, `iff`, `valI64`) — a helper may take a string literal argument (`optSuffix(" — ", FullName)`).
A name outside this vocabulary fails generation: the vocabulary *is* the contract between the descriptor
DSL and the hand-written render layer.

## 3. State the test

Every command needs a `test` block (or a named `also` scenario) or a top-level `testSkips` entry with its
reason — `gen/main_test.go` enforces the parity in both directions. A block states only what is
test-specific:

- `args` — override a positional by param name (`"q": "{User}"`, or a value with placeholders in it:
  `"fx-no-such-user-{Unique}"`); a positional bound to a *query* param always needs this.
- `flags` — values for body/param fields by descriptor name; placeholders allowed.
- `expect` — substrings the stdout must contain.
- `after` — a raw GET post-condition: `op`, `params` for path params the command's own path does not
  carry (name them — usually `{ID}`), `query`, `status` (404 after a delete), `contains`, or `rowCount`
  (stdout lines == the array's length — the parity proof for page 1 of a global collection such as
  `org list`, where membership of a just-seeded entity is not guaranteed).
- `fail` — the command must exit non-zero with this on stderr. The text must be what a mechanism
  produces: `required flag(s) "x" not set` for an absent required flag, `--x is required` only when the
  scenario passes `--x ""` (an absent flag is reported the other way). Nothing else may accompany it.

**Placeholders** resolve wherever a test states a value: `{Field}` from the fixture set, `{ID}` from the
first `#N` the command prints, `{Unique}` a per-case token no earlier run has used (a host-scoped create
lands on the shared graph, so its name must be unique across runs).

**Needs derive.** Positional args resolve through the rule table like the API parity cases; naming a
fixture field anywhere in the block (`{PRBranch}` in a flag) implies the need that seeds it
(`fxNamedFields`). A mutating command (any method but GET) runs on a **fresh fixture clone** seeded with
exactly those needs; a read runs on the shared graph.

**The refusals** (`TestPolishPlannerRefuses` pins each): no test and no skip; a post-condition that is not
a GET; a post-condition reading an entity the command's path does not carry without naming it (the rule
table would resolve it to the *seeded* one — a vacuous assertion); a flag unknown to the descriptor; a
placeholder naming no field; `{ID}` as an arg or a flag value (the command has not run yet); `fail`
combined with `expect`/`after`; `rowCount` on a single-object return; a query `after` param that is not
one; a `testSkips` entry naming no command; `required` on a bool/int body field (a check that cannot
fail is not a rule). A refusal is the pattern telling you the test cannot state what you meant — fix
the block, never bypass it.

## 4. Regenerate and check

```console
bash .github/fork/regen.sh            # SDK, raw + polished commands, both test files; must leave no drift
go test ./client-go/gen/...           # parity both directions, refusals, field pins, deterministic output
bash .github/fork/test-delta.sh       # the hermetic tier CI runs
```

Then the live suite against a local container (the recipe in [[how-to-test-a-build]]; the CI job does the
same on `forgejo-ci:pr`). Target your case first: `go test ./tests/integration/ -run
TestGenerated_Commands/<group>/<name>`.

**Running the suite where the runner lives:** the self-hosted runner shares one host with everything
else on it, and the integration job peaks at several GB (image build + `go test`). A full local run of
the same suite alongside an in-flight CI job — or a model-loading workload on the host — has OOM-killed
the job (exit 137) and the runner service. On that host the local mirror is the hermetic tier plus
targeted cases; the full suite runs on CI, or locally only with no CI job in flight.

## 5. When the pattern cannot state it — the `extra` seam

A descriptor command is **one operation + one render**. What that cannot express stays hand-written and
is mounted by the group's `extra`:

- several operations per command (`pr status`: PR → head SHA → combined status);
- git state on disk (clone, checkout, push), host/auth flows, multi-step lifecycles.

Hand-written commands are proven by `TestCLICommands` (`cli_commands_test.go`) — keep that subtest to
what the descriptor cannot state, and say so in its comment. The `issue` group's `label` command is the
existing example.

## 6. Check after each implementation

Every change that goes through this pattern ends with this list — it is the PR template's
"tools" item, and `AGENTS.md` points here:

1. `regen.sh` leaves no drift and the generated files are committed (CI's drift check refuses a stale
   one).
2. `go test ./client-go/gen/...` is green — the new command has exactly one test or a stated skip.
3. `test-delta.sh` is green.
4. The live suite is green on a fresh container, your case included.
5. **Mutation probe:** break the command (wrong column, dropped field, wrong binding) and confirm its
   generated case goes red; restore. A test that survives nonsense is not coverage.
6. **Did the pattern grow?** If you added a capability — a placeholder kind, a fixture need, a descriptor
   field, a render helper, a refusal — update this page and the descriptor's `$comment` in the same
   change. The page describes the surface as it is; a capability without a line here does not exist for
   the next implementer.
7. **New fixture need?** Seed it in `fixtures_test.go` in dependency order (`fxOrder`), add it to
   `fxAll`, and let `_fxFields` pin the fields; the dead-field audit fails the build for an orphan.
8. **Server misbehaved?** Pin the observed status (`apiExpectStatus`, `after.status`) so the suite keeps
   telling the truth, and file it upstream — the fork does not carry server behaviour differences.

Related: the same chain emits the MCP server — [[how-to-expose-an-api-feature-in-fj-mcp]]; why the CLI is generated from the server's own template — [[explanation-architecture]]; where a
change belongs — [[how-to-add-a-feature]]; the boundary rules — [[reference-components]].

<!-- v2 -->
