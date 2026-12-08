# How-to — expose an API feature in `fj-mcp` (the descriptor pipeline, third emission target)

**Task:** expose the descriptor-declared operations that become `fj` commands as [Model Context
Protocol](https://modelcontextprotocol.io) tools — without hand-writing a tool, a schema or a test.
`fj-mcp` is the monorepo's MCP server: a **second consumer** of the chain in
[[how-to-expose-an-api-feature-in-fj]]. Nothing about an operation is written twice.

**Status: implemented** (2026-12-08) — tracked in
[issue #206](https://github.com/rezusforks/forgejo-monorepo/issues/206). The phase table is the live
record: update it in the same change that moves the code, like §6 of the `fj` page says.

## 0. Why generated, and whose design

Two existing servers were surveyed (2026-12-05) and neither is the model:

- [gitea.com/gitea/gitea-mcp](https://gitea.com/gitea/gitea-mcp) — Gitea's **official** server, on the
  official `modelcontextprotocol/go-sdk`. Its **consolidated tool** design is adopted: one tool per
  domain exposing operations through a `method` parameter (a flat tool per endpoint would flood the
  LLM's tool list). Its contract-test discipline is adopted too: properties every tool must hold,
  never a snapshot. But it speaks the Gitea API — it can never serve the fork-only endpoints our
  swagger carries, which is precisely what a generated server can.
- `forgejo-mcp` (b4mad/agentic-forges) — hand-written: community SDK, a third-party Forgejo SDK, its
  own HTTP layer. The bolt-on shape this monorepo exists to avoid.

**The stack:** official `github.com/modelcontextprotocol/go-sdk` (Google-maintained; v1.9.1, Go
1.26-compatible), server code in the fj module — `fj/pkg/mcp` with binary `cmd/fj-mcp` — consuming
`client-go` exactly like `fj` does. The originally sketched separate `fj-mcp` staging module was
dropped during implementation, for two structural reasons: fj's key store lives under
`fj/internal/` (unimportable from a sibling module), and the generated MCP cases run in fj's
integration package, where the fixture graph already lives — one module carries both binaries
without coupling `pkg/mcp` to `pkg/cmd`. stdio transport; auth precedence `--token` → fj key store
(`fj auth login`'s store) → `FORGEJO_TOKEN`, host from `--host`/`FORGEJO_HOST`; **read-only mode**
(`--read-only`) hides mutating methods at registration — the same mutation classification the test
harness already derives.

## 1. The chain — one more node

```mermaid
flowchart LR
    D[client-go/gen/polish.json<br/>the descriptor] ==>|go run ./gen<br/>-mcp-out| M[fj/pkg/mcp/zz_generated_mcp.go<br/>tools + methods + schemas + handlers]
    S[client-go/spec/swagger.json] -.->|op = operationId| D
    D ==>|-mcp-test-out| T[fj/tests/integration/<br/>zz_generated_mcp_test.go<br/>the cases' table]
    F[fixtures_test.go<br/>fixture graph] -.->|fxClone namespace| H[mcp_case_test.go<br/>the harness]
    M ==>|NewInMemoryTransports| H
    H ==>|runs on| L[a live Forgejo]
```

The same generator, one more flag pair (`-mcp-out`, `-mcp-test-out`), the same hermetic contract:
what the generator derives must re-render byte-identical, or CI refuses the tree. The table is
planned by `planPolishTests` — the same plan as the CLI suite — so one descriptor edit extends both
surfaces and both suites together, and the MCP harness **is** the CLI harness structurally: reads
share `fxShared`, every mutating case clones exactly its planned needs (`fxClone`) — fresh entities
per case, so case order never matters (this became true in #208; the first cut used one union
namespace plus a redirect seam, which made order load-bearing — the review caught it).

## 2. The mapping

| descriptor | MCP |
|---|---|
| group (`issue`, `pr`, `user`, `org`, `milestone`, `review`, `status`) | one **tool** named after the group |
| command in the group | a value of the tool's `method` enum |
| `args` | schema properties, required — enforced by the handler |
| `params` | optional schema properties (a string `default` becomes the handler's fallback and the schema's `default`) |
| `consts` | optional schema properties whose `default` **is** the pinned value (numeric pins only): absent falls back to the pin, so `page`/`limit` stay overridable and the pin stays documented (#208) |
| body `required: true` | enforced by the handler before the call (the CLI's `requiredText` semantic: missing **or empty** refuses) |
| `op` (swagger operationId) | handler calling the client-go method |
| output | JSON text of the API response; the CLI's rendered `lines` stay CLI-only |
| `Empty` / `entries` | the case's emptiness kind: a bare array answers `[]`; an entries field must be absent or empty (the server omits empty arrays) |
| `extra` (`newPrStatusCmd`…) | the seam: hand-written method handlers mount beside generated ones |

One consolidated tool cannot express per-method requiredness in schema `required` (the properties
are a union), so requiredness is **handler-enforced** with a clear `isError` message — the same
contract the CLI's required-flag surface states. For the same union reason a shared property can
carry only one `description`, so the **tool menu states each method's own signature**
(`- reply (write): … — takes: index, id, body`); a client reads the line instead of guessing which
unioned description applies (#208). Typed extraction is strict everywhere: a fractional or
out-of-range number, a non-bool, a non-string in a string array is a **named refusal**, never a
silently coerced value — required and optional paths share one coercion helper. Errors map to
`tools/call` results with `isError: true`; only a malformed arguments payload is a JSON-RPC error
(the gitea-mcp convention).

## 3. The testing contract — like the CLI

1. **Hermetic drift gate** — `-mcp-out` outputs join `regen.sh` / `test-delta.sh`; a stale
   `zz_generated_mcp.go` fails CI like any generated file.
2. **Generator unit tests** — every new derivation and refusal pinned; `TestPolishPlannerRefuses`
   grows.
3. **Contract test in `fj/pkg/mcp/contract_test.go`** — properties, not snapshots: every descriptor
   group has a tool, every command a method, **method set == descriptor set** (parity both
   directions, read from `gen/polish.json` at test time), schemas carry the method enum and the
   owner/repo requirement, read-only mode over the real protocol exposes no mutating method and
   hides none of the reads; **every optional binding (param/body flag, const) is pinned as a
   property** — a dropped optional prop narrows the surface silently, so the pin refuses it (#208) —
   consts carry their pinned defaults, menu lines state per-method signatures, and a nil-client
   session proves wrong-typed arguments get named refusals before any API call.
4. **Generated integration cases** — one per descriptor command via `NewInMemoryTransports()`:
   in-process MCP client ↔ server, server → client-go → the same throwaway container; refusal cases
   assert `isError`; the CLI's fixture discipline (`fxShared` for reads, `fxClone` per mutating
   case), `{Unique}`, `fxNamedFields`. Expect entries the MCP surface cannot assert are dropped at
   generation, and a read case left asserting nothing (no tokens, no after-check, no emptiness) is
   **refused** — reads may need real after-checks, and `status/view` / `repo/compare` gained them
   (#208).
5. **Mutation probe** — break a handler/schema, its case goes red, restore.
6. **Feature matrix** — obligations gain MCP evidence; re-homed, never deleted.

No new CI job: the cases run in the existing hermetic and integration tiers.

## 4. Phases

| # | scope | status |
|---|---|---|
| 1 | `-mcp-out`/`-mcp-test-out` targets; `fj/pkg/mcp` + `cmd/fj-mcp`; stdio; auth; read-only; drift gate | **done** (2026-12-08) |
| 2 | contract test; 41 generated in-memory cases (live-green); feature-matrix `mcp:` evidence (62 checks); wiki/AGENTS updated | **done** (2026-12-08) |
| 3 | pattern widenings discovered en route (generator/planner/harness only — never per tool): landed with 1–2 — required-body refusal, string defaults, mixed-scope refusal, FailToken derivation | **done** |
| follow-up | #208 — CLI-parity harness (per-case clones, seam deleted), consts as optional pagination props, per-method menu signatures, strict typed extraction, contract completeness pins, assert-nothing guard | **done** (2026-12-08) |
| follow-up | stateless HTTP transport + token passthrough | separate issue |

Out of scope for v1: HTTP transport, OAuth passthrough, MCP resources/prompts (tools capability only),
polish `mcp:` description blocks.

## 5. Check after each implementation

The `fj` page's [§6 list](how-to-expose-an-api-feature-in-fj#6-check-after-each-implementation) applies
verbatim, plus two MCP-specific items:

9. **Contract test still honest?** A tool or method that exists only in hand-written code (the `extra`
   seam) is declared in the contract test, not hidden from it.
10. **Phase table updated** in the same PR that moves the code — this page is the design of record;
    a phase that silently drifted does not exist for the next implementer.

Related: the shared chain — [[how-to-expose-an-api-feature-in-fj]]; where a change belongs —
[[how-to-add-a-feature]]; the component boundary rules — [[reference-components]].
