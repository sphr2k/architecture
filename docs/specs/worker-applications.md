# Contract-first Worker applications

Agreed target under [ADR-025](../adr/025-worker-applications.md). The optional application variant and managed template updates require implementation and verification before products can rely on them.

## Define an operation

Start with the task the caller needs to perform. The product owns one oRPC contract per operation and groups related contracts into routers. Define the following before writing the handler.

| Concern | Contract |
| --- | --- |
| Data | Zod input and output schemas with explicit public fields, defaults, bounds and optional values |
| Failure | Stable error codes, public data and the REST status where applicable |
| REST | Method, path, operation ID and documentation for a public route |
| RPC | Typed procedure path for an intended client |
| MCP | Explicit tool metadata, stable name, purpose, argument descriptions and side effects |

Keep shared types and schemas free of server imports. A client importing a contract must build without bundling Drizzle, Worker bindings or the MCP server runtime. Use the upstream metadata helpers and check the client bundle. Generate the OpenAPI document from the same REST selection that the Worker serves. Keep generated output reproducible.

### Example

A search for an item returns the matching item and box identifiers, their display names and a cursor. The contract bounds the page size. Internal ownership fields never appear in the result. The authenticated principal determines which inventory is searched.

| Operation | Typed RPC | REST | MCP |
| --- | --- | --- | --- |
| Search accessible inventory | `items.search` | `GET /api/items/search` | `find_items` |
| Change a browser preference | `preferences.update` | — | — |
| Pack several items in one action | — | — | `pack_box` |

These are examples. A dash means that the operation must be unreachable through that transport. A compound tool may have its own contract and call the same application functions as other operations. Define its atomicity, retry behavior and partial failures before enabling writes.

## Run a request

1. The Worker dispatches enabled routes before the static asset fallback. A typical application uses `/api/*`, `/rpc/*` and `/mcp`. Disabled routes must not fall through to a successful HTML response.
2. The transport authenticates the caller and supplies a request-scoped principal, granted permissions and request context. Preserve existing token, session and Access policies. Validate browser origins for cookie-authenticated writes. An untrusted request parameter cannot establish the principal or grant access.
3. Build explicit router selections for each transport. A missing OpenAPI annotation alone does not ensure a procedure is unreachable. Use `implement(contract)` and reuse implemented procedures across selections. For server-side composition call the application directly.
4. Validate the input and authorize the action against the target resource before reading or changing it. Apply the same rule to every entry point, including compound tools. Resolve the appropriate Durable Object from trusted application context and authorized identifiers.
5. Map the result or a defined error to the client's protocol. Preserve compatibility envelopes where required. Keep unexpected error details and credentials out of responses. Avoid logging private payloads.

### MCP publication

Use the SDK's stateless Fetch handler for independent calls when it meets the product's needs. Existing Cloudflare Agents transports can stay in place. Keep caller identity local to each request. Register only contracts carrying explicit tool metadata.

```ts
import { getMcpToolMeta, McpRegistrar } from '@orpc/mcp'
import { ZodToJsonSchemaConverter } from '@orpc/zod'

const registrar = new McpRegistrar(router, {
  converters: [new ZodToJsonSchemaConverter()],
  filter: contract => Boolean(getMcpToolMeta(contract)),
})
```

The filter controls discovery. Each invocation still requires authorization. Set read-only, destructive and idempotency hints according to actual behavior, especially when a search uses POST. Preserve existing tool names, argument defaults, result shapes and error behavior. A thin adapter is appropriate when a legacy client depends on a different shape.

## Persist data

Choose the Durable Object boundary according to which records must change atomically. For example, two boxes in one inventory can share an object so a move can commit in one transaction. A change across objects needs an explicit recovery strategy.

Use native Durable Object RPC for coarse operations and Drizzle's durable SQLite driver and migrator inside the object. Bundle generated migrations as SQL text and finish migration before serving requests. On failure, reject requests to the affected object and report the migration failure. Test new and previously populated storage in workerd. A code rollback must tolerate the schema already applied.

## Distribute changes

| Change | How it reaches an existing product |
| --- | --- |
| Delivery behavior | The existing `product.yml@main` caller uses the central workflow on its next run. |
| Agent guidance | Resolve the [central guide](../../agents/README.md) once at the start of the next assignment. |
| Upstream or shared runtime library | Renovate proposes a dependency update. Product checks exercise the resulting build. |
| Managed project file | An opted-in product receives a Copier diff through Renovate after the update path below is proven. |
| Product code, contracts, migrations or local policy | The product owner changes them in a product PR. A scaffold fix alone cannot patch existing code. |

### Bootstrap and later updates

Keep the existing [one-time bootstrap](../ci/README.md). Extend the TypeScript Worker profile with an optional contract-first example. Keep the basic Worker small. Enable UI, storage and MCP only where used. Include the relevant local tests and the existing workflow caller. Keep live bindings, secrets and deployment settings in the deployment repository.

The previous [pin-based update flow](https://github.com/sphr2k/ci/pull/262) was retired. Do not restore workflow pins. For repeatable template updates, first demonstrate the following in a disposable consumer.

1. Isolate a small set of managed files, such as a shared test configuration. Keep starter code, migrations, business schemas, workflows and product settings outside the update set. Do not make a whole repository subject to re-rendering.
2. Render a tagged template revision and commit its Copier answers with the source, version and non-sensitive parameters. An existing product adopts the baseline through a reviewed diff that preserves its local changes.
3. Publish a second compatible template tag. Use the native [Renovate Copier manager](https://docs.renovatebot.com/modules/manager/copier/) to propose the diff without execution hooks. Verify the manager selects the intended tags independently of unrelated CI releases.
4. Verify the expected change, an unchanged second run, preservation of local edits and a conflicting update that cannot merge. Exercise the actual required product check. Until these pass, keep automated template updates disabled.

If the CI repository cannot supply an independent version stream, evaluate a separate template repository under [CI ADR-003](../ci/adr/003-scaffolding.md). A new generator or update service is unnecessary.

## Acceptance

- Render the minimal Worker and the application variant. Verify both with the product's normal checks and a Worker build. Exercise the full variant and one with optional surfaces disabled.
- Run a representative operation through every enabled transport against the same fixture in workerd. Compare business results and defined failures after accounting for protocol envelopes. Reject malformed, unauthenticated and unauthorized calls, including a request for another inventory. Prove rejected writes leave state unchanged.
- Compare generated OpenAPI paths and MCP `tools/list` against independently reviewed expectations. Check parameters, required fields and output schemas. Call excluded operations directly to prove they are unreachable. Fail on duplicate tool names, accidental additions or incompatible changes without an explicit compatibility plan.
- Add an internal database column and prove that public schemas and returned fields stay unchanged. Exercise migration from the preceding schema, restart and verify the data.
- For an existing application, capture its current REST and MCP behavior first. Migrate one read operation and compare results before moving writes. Avoid changing storage and transport contracts in the same step.

## Implementation references

| Source | Pattern to reuse |
| --- | --- |
| [Flaretifacts contract](https://github.com/nikuscs/flaretifacts/blob/main/src/types/rpc.types.ts) and [MCP adapter](https://github.com/nikuscs/flaretifacts/blob/main/src/mcp/mcp.server.ts) | Metadata on oRPC contracts and a thin Worker adapter |
| [Start UI Web](https://github.com/BearStudio/start-ui-web/blob/main/src/server/mcp/server.ts) | Explicit tool opt-in |
| [Init](https://github.com/kyh/init/blob/main/apps/web/src/lib/agent/mcp-parity.test.ts) | Tests of the published tool inventory and documented exceptions |
| [Better Chat](https://github.com/oscabriel/better-chat/blob/main/apps/server/src/db/do/user-durable-object.ts) | Drizzle and migrations inside a SQLite Durable Object |
| [oRPC Worker tests](https://github.com/middleapi/orpc/blob/main/packages/cloudflare/tests/mcp-registrar.test.ts) | Request isolation and registration after an interrupted request |
