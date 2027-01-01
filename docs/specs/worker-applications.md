# Worker application profiles

Agreed target under [ADR-025](../adr/025-worker-applications.md). Each profile is a kit. Its core is fixed, and a product adds only the building blocks it needs. The reference applications, scaffold variants and managed template updates each require their own verification.

## Choose a profile

Ask what happens when two devices change the same data while disconnected. If both edits can stand or a documented merge rule resolves them, consider local-first. If the operation must succeed or fail as a unit before the user can proceed, prefer contract-first. A few server-only decisions can coexist with local editing.

| Product | Decision | First proof |
| --- | --- | --- |
| [nxdns](https://github.com/sphr2k/nxdns) | First contract-first adoption, with typed RPC and KV | The dashboard and the tests call every operation through the same contract. |
| Flareding | Contract-first canary for REST and MCP, with a Durable Object | One bookmark lookup preserves the existing REST and MCP interfaces. |
| Moving Boxes RW | Local-first reference | Two devices edit an inventory offline, reconnect and agree on its contents without duplicate box codes. |
| OpenGym | TBD | Establish which workout edits must work offline, how concurrent changes should resolve and which operations require immediate server validation. No adoption or migration follows from this decision. |

For either profile, identify the dataset owner, authenticated principal, permissions and durable write path. Authenticate each enabled entry point, including WebSocket upgrades and optional tools. Authorize the requested action independently of discovery and UI controls. Keep credentials and private product data out of fixtures and logs. A missing API or sync route must not fall through to a successful HTML response.

## Contract-first

### Choose the building blocks

The contract is the fixed core: oRPC procedures with Zod schemas, defined errors and authorization in front of every handler. Every other block is a choice of the product. All variants are equally valid, and a later change of one block leaves the contract as it is.

| Block | Variants | Choose by |
| --- | --- | --- |
| Transport | Typed RPC, REST with OpenAPI, MCP. Any selection, at least one. | Who calls. A product whose only client is its own dashboard needs typed RPC alone. |
| Storage | KV, or a SQLite Durable Object with Drizzle. Both, for separate data. None, if nothing is stored. | How writes must behave, see [Persist data](#persist-data) |
| Browser | The [frontend stack](../adr/027-common-shell.md) with the Common Shell. None, without a user interface. | Whether people use it in a browser |
| Sign-in | Cloudflare Access, sessions or tokens | The callers that already exist |

Parts that several products need in the same form come from the [Worker kit](worker-kit.md).

Install only the packages of the chosen blocks. The sections below on REST, MCP and Durable Objects apply to products that use them.

Routes whose format somebody else defines stay outside the contract. Examples are DNS over HTTPS, an Apple configuration profile and image files. They still need their own authentication and tests.

### Define an operation

Start with the task the caller needs to perform. The product owns one oRPC contract per operation and groups related contracts into routers. Name an operation after what the caller wants, such as blocking a domain. Replacing a whole stored document lets a stale browser tab undo the changes of another device. The name becomes an address in the browser, and ad blockers refuse some of them: EasyPrivacy blocks everything below `/rpc/log/`. Avoid names of measuring and logging, such as `log` or `track`. Define the following before writing the handler, for the transports in use.

| Concern | Contract |
| --- | --- |
| Data | Zod input and output schemas with explicit public fields, defaults, bounds and optional values |
| Failure | Stable error codes, public data and the REST status where applicable |
| REST | Method, path, operation ID and documentation for a public route |
| RPC | Typed procedure path for an intended client |
| MCP | Explicit tool metadata, stable name, purpose, argument descriptions and side effects |

Keep shared types and schemas free of server imports. A client importing a contract must build without bundling Drizzle, Worker bindings or the MCP server runtime. Code that calls the contract must be type-checked, in the browser too. Plain JavaScript gains nothing from a contract. A browser client can import the contract as a type, which keeps Zod out of its bundle. Use the upstream metadata helpers and check the client bundle. With REST, generate the OpenAPI document from the same REST selection that the Worker serves. Keep generated output reproducible.

### nxdns reference

nxdns has one API client, its dashboard, and stores a few small documents in KV. It is the first product on the smallest kit: contract, typed RPC and KV. Its [contract](https://github.com/sphr2k/nxdns/blob/main/src/contract.ts), [handlers](https://github.com/sphr2k/nxdns/blob/main/src/api.ts) and [client](https://github.com/sphr2k/nxdns/blob/main/src/client.ts) are the files to start from.

- All operations of the dashboard moved to the contract in one step. Nobody else calls them, so there was no old wire format to preserve.
- The DNS endpoint, the Apple profile and the site icons stay ordinary routes.
- The allowlist and the denylist change through operations on one domain.
- The tests call the Worker through the same typed client as the dashboard.
- The [Worker kit](worker-kit.md#order) starts here as a folder. The dashboard moves to the Common Shell after the contract.

Practice added these rules:

- **Type checks:** The browser code gets a TypeScript configuration of its own, because the types of browsers and Workers contradict each other. The required check runs both.
- **Input that a person types:** Accept it as a string and check it in the handler, which throws a defined error such as `INVALID_DOMAIN`. If a schema rejects it, the client learns only that validation failed. Schemas remain right for values that the interface itself builds.
- **Imports:** The client imports the contract as a type. The server does not import the client, not even for a constant, because the bundle would then contain it.

REST, MCP and Durable Objects remain for Flareding to validate.

### Flareding canary

Capture existing behavior with synthetic bookmarks. Migrate the read-only lookup first and keep the current store, authentication and routes intact. Define the shared lookup by ID once. Adapt its response at each boundary.

| Entry point | Compatibility requirement |
| --- | --- |
| Linkding `GET /api/bookmarks/{id}/` | Preserve the path, status, bookmark fields and absolute favicon URL. |
| MCP `get_bookmark` | Preserve the numeric ID, tool name, read-only hints, wrapped bookmark result and tool error for a missing ID. |
| Typed RPC | No new public endpoint is required to validate the canary. |

Compare the existing and candidate handlers on the same fixtures, including missing IDs and denied requests. Assert each wire format independently. Preserve differences that clients rely on. If a comparison fails, keep the old handler for that entry point. Move writes only after the lookup passes. Record the verification against the product revision.

### Run a request

1. The Worker dispatches enabled routes before the static asset fallback. A typical application uses `/api/*`, `/rpc/*` and `/mcp`. Disabled routes must not fall through to a successful HTML response.
2. The transport authenticates the caller and supplies a request-scoped principal, granted permissions and request context. Preserve existing token, session and Access policies. Validate browser origins for cookie-authenticated writes. An untrusted request parameter cannot establish the principal or grant access.
3. Build explicit router selections for each transport. A missing OpenAPI annotation alone does not ensure a procedure is unreachable. Use `implement(contract)` and reuse implemented procedures across selections. For server-side composition call the application directly.
4. Validate the input and authorize the action against the target resource before reading or changing it. Apply the same rule to every entry point, including compound tools. Resolve the storage, such as a KV key or a Durable Object, from trusted application context and authorized identifiers.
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

### Persist data

| | KV | Durable Object with Drizzle |
| --- | --- | --- |
| Fits | Small documents and generated files that are read often and written rarely | Records that are queried, related or changed together |
| Writes | The last write to a key wins, at most one write per second and key. There are no transactions. | Transactions inside one object |
| Reads | Other locations can see the old value for a minute or longer | Always current |
| Schema change | The code that reads a value accepts what the previous release has written | Migrations |

Choose KV when a lost simultaneous write is acceptable and a stale read does no harm. Choose a Durable Object when two writes must not overwrite each other, or when a change spans several records. Keep the store behind the application logic, so that handlers and contracts do not know which one is in use.

**KV.** Validate values when reading them, because nothing else enforces their shape. Read the current value right before changing it, and change only what the operation is about. Write data that others refer to first and the reference last.

**Durable Object.** Choose its boundary according to which records must change atomically. For example, a bookmark and its tag associations can share an object. A change across objects needs an explicit recovery strategy.

Use native Durable Object RPC for coarse operations and Drizzle's durable SQLite driver and migrator inside the object. Bundle generated migrations as SQL text and finish migration before serving requests. On failure, reject requests to the affected object and report the migration failure. Test new and previously populated storage in workerd. A code rollback must tolerate the schema already applied.

## Local-first

### Replicate one readable dataset

The browser reads and edits a TinyBase `MergeableStore` through React hooks. Persist it locally in IndexedDB and connect the WebSocket synchronizer to the Worker. The Worker authenticates the connection and resolves an authorized dataset to a `WsServerDurableObject`. Use a TinyBase Durable Object SQL persister to restore the server replica after eviction. Keep synchronization metadata with the data.

A client can read the entire store on an authorized path. Separate datasets whenever readers differ. Keep access policy and private server metadata outside the replicated store. Scope local persistence by account and dataset. On sign-out or access loss, disconnect and prevent the next user from reading the previous cache. Revocation cannot recall copies already held by an offline device.

Enforce access on the server with `authorize`, `canWriteCell` and `canWriteValue` where supported by the selected TinyBase release. Cover deletions as well as updates. Deny direct client writes to server-owned fields. Restrict changes to permitted rows and valid values. Recheck access on reconnect and define how active sessions are invalidated. Test the actual synchronized result after a rejected edit.

### Decide which changes may merge

Use stable identifiers generated independently of display names and numbers. Document how concurrent edits, deletes and retries resolve. TinyBase's last-write-wins merge can resolve competing edits to a cell. It cannot guarantee that two different records have distinct business keys. Keep decisions requiring uniqueness or atomic changes under one authority.

For Moving Boxes RW, use one authorized store per move. The following example makes the distinction concrete.

| User action | Behavior |
| --- | --- |
| Add two different items offline | Give each item a stable ID. Both survive reconnection. |
| Rename the same item on two devices | Accept the merge winner for the name. Verify convergence in both reconnect orders. |
| Remove a box while another device edits an item | Keep a deletion marker. Hide contents of deleted boxes and retain conflicting items for recovery. A stale edit cannot restore the box. |
| Assign a final box code | Keep a draft ID while offline. The object assigns the unique code online. A retry with the same draft ID returns the same assignment. |

Only acknowledge a final assignment after durable persistence. Serialize competing allocations inside the move and prevent clients from overwriting the assigned code through sync. If the selected implementation cannot enforce these constraints, keep assignment unavailable until the server can enforce them. The reference does not change the existing archive or authorize a data migration.

### Optional commands and MCP

Use narrow Worker commands backed by native Durable Object RPC for operations that require coordination. Ordinary reads and edits stay local. An MCP tool can use the SDK directly and call the same authorized object method. It must update the store that participates in sync, preserve its merge metadata and report failure if the operation cannot complete. Verify propagation to connected clients and after reconnection before enabling tool writes. Do not write directly to the persister's SQL tables.

## Distribute changes

| Change | How it reaches an existing product |
| --- | --- |
| Delivery behavior | The existing `product.yml@main` caller uses the central workflow on its next run. |
| Agent guidance | Resolve the [central guide](../../agents/README.md) once at the start of the next assignment. |
| Upstream library or the [Worker kit](worker-kit.md) | Renovate proposes a dependency update. Product checks exercise the resulting build. |
| Managed project file | An opted-in product receives a Copier diff through Renovate after the update path below is proven. |
| Product code, contracts, migrations or local policy | The product owner changes them in a product PR. A scaffold fix alone cannot patch existing code. |

### Bootstrap and later updates

Keep the existing [one-time bootstrap](../ci/README.md). Keep the minimal TypeScript Worker as the default. Offer contract-first and local-first examples separately after their respective product checks pass. Select only the libraries and tests of the chosen profile and building blocks. Leave out UI, storage and MCP where they are not used. Include the relevant local tests and the existing workflow caller. Keep live bindings, secrets and deployment settings in the deployment repository.

The previous [pin-based update flow](https://github.com/sphr2k/ci/pull/262) was retired. Do not restore workflow pins. For repeatable template updates, first demonstrate the following in a disposable consumer.

1. Isolate a small set of managed files, such as a shared test configuration. Keep starter code, migrations, business schemas, workflows and product settings outside the update set. Do not make a whole repository subject to re-rendering.
2. Render a tagged template revision and commit its Copier answers with the source, version and non-sensitive parameters. An existing product adopts the baseline through a reviewed diff that preserves its local changes.
3. Publish a second compatible template tag. Use the native [Renovate Copier manager](https://docs.renovatebot.com/modules/manager/copier/) to propose the diff without execution hooks. Verify the manager selects the intended tags independently of unrelated CI releases.
4. Verify the expected change, an unchanged second run, preservation of local edits and a conflicting update that cannot merge. Exercise the actual required product check. Until these pass, keep automated template updates disabled.

If the CI repository cannot supply an independent version stream, evaluate a separate template repository under [CI ADR-003](../ci/adr/003-scaffolding.md). A new generator or update service is unnecessary.

## Acceptance

### Shared scaffold

Render the minimal Worker and each implemented profile with the product's normal checks and a Worker build. Verify that disabled routes are unreachable and unused libraries stay out of the bundle. Keep existing consumers on their current design until they explicitly adopt a profile.

### Contract-first checks

- Run a representative operation through every enabled transport against the same fixture in workerd. Compare business results and defined failures after accounting for protocol envelopes. Reject malformed, unauthenticated and unauthorized calls, including a request for another account. Prove rejected writes leave state unchanged.
- For REST and MCP, compare generated OpenAPI paths and `tools/list` against independently reviewed expectations. Check parameters, required fields and output schemas. Call excluded operations directly to prove they are unreachable. Fail on duplicate tool names, accidental additions or incompatible changes without an explicit compatibility plan.
- Add an internal field to the stored data and prove that public schemas and returned fields stay unchanged. With Drizzle, exercise migration from the preceding schema, restart and verify the data. With KV, read values that the preceding release has written.
- For an existing application, capture its current REST and MCP behavior first. Migrate one read operation and compare results before moving writes. Avoid changing storage and transport contracts in the same step.

### Local-first checks

- Use two browser stores and a real Worker runtime. Disconnect, edit, reload offline and reconnect in both orders. Verify convergence, persistence after object eviction and restoration of merge metadata.
- Attempt cross-dataset access and unauthorized edits through sync as well as any command or tool. Verify that a rejected change cannot reach other replicas and the rejected client reconciles. Test account switching and reconnect after revocation.
- For Moving Boxes RW, test the four cases above. Race two final code requests in the same category, retry after a lost response and restart the object. Require distinct codes for different drafts and a stable code for the same draft.
- If MCP writes are enabled, exercise a tool while one browser is online and another is disconnected. Verify both eventually observe the same accepted change without a second write path.

## Implementation references

| Source | Pattern to reuse |
| --- | --- |
| [Flaretifacts contract](https://github.com/nikuscs/flaretifacts/blob/main/src/types/rpc.types.ts) and [MCP adapter](https://github.com/nikuscs/flaretifacts/blob/main/src/mcp/mcp.server.ts) | Metadata on oRPC contracts and a thin Worker adapter |
| [Start UI Web](https://github.com/BearStudio/start-ui-web/blob/main/src/server/mcp/server.ts) | Explicit tool opt-in |
| [Init](https://github.com/kyh/init/blob/main/apps/web/src/lib/agent/mcp-parity.test.ts) | Tests of the published tool inventory and documented exceptions |
| [Better Chat](https://github.com/oscabriel/better-chat/blob/main/apps/server/src/db/do/user-durable-object.ts) | Drizzle and migrations inside a SQLite Durable Object |
| [oRPC Worker tests](https://github.com/middleapi/orpc/blob/main/packages/cloudflare/tests/mcp-registrar.test.ts) | Request isolation and registration after an interrupted request |
| [TinyBase Durable Objects](https://tinybase.org/guides/integrations/cloudflare-durable-objects/) and [MergeableStore](https://tinybase.org/guides/synchronization/using-a-mergeablestore/) | Local persistence, synchronization and conflict resolution |
| [TinyBase authorization](https://tinybase.org/api/synchronizer-ws-server-durable-object/classes/creation/wsserverdurableobject/methods/authorization/authorize/) and [read boundary](https://tinybase.org/api/synchronizer-ws-server/type-aliases/authorization/clientaccess/) | Control admission and writes to a fully readable store |
