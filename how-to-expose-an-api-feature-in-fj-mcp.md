# How-to — expose an API feature in `fj-mcp` (the descriptor pipeline, third emission target)

**Task:** expose the descriptor-declared operations that become `fj` commands as [Model Context
Protocol](https://modelcontextprotocol.io) tools — without hand-writing a tool, a schema or a test.
`fj-mcp` is the monorepo's MCP server: a **second consumer** of the chain in
[[how-to-expose-an-api-feature-in-fj]]. Nothing about an operation is written twice.

**Status: designed, not yet implemented** — tracked in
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

**The stack:** official `github.com/modelcontextprotocol/go-sdk` (Google-maintained; v1.9, spec
2026-07-28, Go 1.26+ — matches our modules), new staging module `staging/src/forgejo.org/fj-mcp` +
root `cmd/fj-mcp`, consuming `client-go` exactly like `fj` does. stdio transport first; auth reuses
fj's key store / env; **read-only mode** hides mutating methods — the same mutation classification
the test harness already derives.

## 1. The chain — one more node

```mermaid
flowchart LR
    D[client-go/gen/polish.json<br/>the descriptor] ==>|go run ./gen<br/>-mcp-out| M[fj-mcp/pkg/mcp/zz_generated_mcp.go<br/>tools + methods + schemas]
    S[client-go/spec/swagger.json] -.->|op = operationId| D
    M ==>|NewInMemoryTransports| T[zz_generated_mcp_case_test.go<br/>the methods' tests]
    F[fixtures_test.go<br/>fixture graph] -.->|fields + needs| T
    T ==>|runs on| L[a live Forgejo]
```

The same generator, one more flag (`-mcp-out`, `-mcp-test-out`), the same hermetic contract: what the
generator derives must re-render byte-identical, or CI refuses the tree.

## 2. The mapping

| descriptor | MCP |
|---|---|
| group (`issue`, `pr`, `user`, `org`, `milestone`, `review`, `status`) | one **tool** named after the group |
| command in the group | a value of the tool's `method` enum |
| `args` | required schema properties |
| `params` | optional schema properties |
| `consts` | server-side constants — kept **out** of the tool schema |
| `op` (swagger operationId) | handler calling the client-go method |
| output | JSON text of the API response; the CLI's rendered `lines` stay CLI-only |
| `extra` (`newPrStatusCmd`…) | the seam: hand-written method handlers mount beside generated ones |

Errors map to `tools/call` results with `isError: true`; malformed requests stay JSON-RPC errors (the
gitea-mcp convention).

## 3. The testing contract — like the CLI

1. **Hermetic drift gate** — `-mcp-out` outputs join `regen.sh` / `test-delta.sh`; a stale
   `zz_generated_mcp.go` fails CI like any generated file.
2. **Generator unit tests** — every new derivation and refusal pinned; `TestPolishPlannerRefuses`
   grows.
3. **Contract test in fj-mcp** — properties, not snapshots: every descriptor group has a tool, every
   command a method, **method set == descriptor set** (parity both directions), schemas match the
   derivation, read/write split matches the mutation classification, README's tool table
   test-pinned.
4. **Generated integration cases** — one per descriptor command via `NewInMemoryTransports()`:
   in-process MCP client ↔ server, server → client-go → the same throwaway container; refusal cases
   assert `isError`; same fixtures graph (`fxOrg`, `fxPull`, `fxPRBranch`, `fxUserRepo`), `{Unique}`,
   `fxNamedFields`.
5. **Mutation probe** — break a handler/schema, its case goes red, restore.
6. **Feature matrix** — obligations gain MCP evidence; re-homed, never deleted.

No new CI job: the cases run in the existing hermetic and integration tiers.

## 4. Phases

| # | scope | status |
|---|---|---|
| 1 | `-mcp-out` target; `fj-mcp` module + `cmd/fj-mcp`; stdio; auth; read-only; drift gate | planned |
| 2 | contract test; generated in-memory cases; feature-matrix evidence; README; wiki/AGENTS updated | planned |
| 3 | pattern widenings discovered en route (generator/planner/harness only — never per tool) | planned |
| follow-up | stateless HTTP transport + token passthrough | separate issue after 1–2 |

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
