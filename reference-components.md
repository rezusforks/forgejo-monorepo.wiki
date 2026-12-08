# Reference — components

The repository is a set of components with strict boundaries. Each row is one component: one module or
directory, one artifact, one source of truth. **Nothing spans two rows.**

## The matrix

| # | Component | Build | Lives in | Ships as | Consumes |
|---|---|---|---|---|---|
| 1 | **Platform** (Forgejo server) | Go | root module `forgejo.org`, `cmd/gitea` | container image `ghcr.io/rezuscloud/forgejo` | nothing of ours — **does not import the staging modules** |
| 2 | **API client** | Go module | `staging/src/forgejo.org/client-go` | library + the generator (`gen/`: SDK, `fj` commands, tests — [[how-to-expose-an-api-feature-in-fj]]) | the swagger template (its source of truth) |
| 3 | **CLI library + binary** | Go module + root entrypoint | `staging/src/forgejo.org/fj` + `cmd/fj` | `fj` binary (release attachment) | client-go |
| 3b | **MCP server** (planned, [#206](https://github.com/rezusforks/forgejo-monorepo/issues/206)) | Go module + root entrypoint | `staging/src/forgejo.org/fj-mcp` + `cmd/fj-mcp` | `fj-mcp` binary — generated tools from the same descriptor | client-go |
| 4 | **Vendored chart** | Helm | `charts/forgejo-monorepo` | OCI chart `ghcr.io/rezuscloud/charts/forgejo-monorepo` (packaged by release) | image from #1 |
| 5 | **Chart overlay** | docs + values | `charts/forgejo-monorepo` | non-production overlay + chart docs | #4 |
| 6 | **Maintenance** | bash + YAML data | `.github/workflows/` + `.github/fork/` | the daily sync, the channels, releases | everything above |

## Boundary rules (machine-checked, not aspirational)

1. **Server ⊄ staging** — the server never imports `forgejo.org/client-go` or `forgejo.org/fj`; separate
   import trees, wired only by root `go.mod` `replace` (proved by: staging deps never leak into the server
   build; `cmd/fj` building from the root module proves the replace graph).
2. **Staging modules never import server internals** — they consume the API surface (client-go) like any
   external consumer.
3. **Overlay ⊄ vendored chart** — Rezuscloud values live in the overlay; the vendored chart stays a drop-in
   (proved by `the vendor-bump workflow (chart)` re-applying only the three deltas).
4. **Maintenance is generic; the fork is data** — `sync.yml`'s only fork-specific datum is the `ROWS` mapping
   table; `sync-validate.sh`'s only fork-specific data are the `SIGNATURES` and the build list. Adding a
   release line or a signature is a data edit, never a script edit.
5. **The repo publishes artifacts; it does not deploy** — image, chart, binary leave through GHCR tagged by
   the version grammar; consumption (who runs it, on which runners) is external by design.

Why these particular cuts: [[explanation-architecture]]. How to respect them when adding code:
[[how-to-add-a-feature]].
