# ADR-025 — Contract-first and local-first Worker applications

Status: accepted

## Context

Some products promise clients a stable set of operations. Others let people work on a shared dataset while disconnected. The first design starts with a request the server can accept or reject. The second starts with a local edit that must converge with other edits later. A storage switch alone cannot account for this difference.

## Decision

Choose one of two profiles for each dataset. The choice determines where a write takes effect, who enforces constraints and what a client can do offline.

| | Contract-first | Local-first |
| --- | --- | --- |
| Starting point | An operation and its public contract | A replicated dataset and its merge rules |
| Browser | Type-checked client over RPC or REST, with TanStack Query | TinyBase React hooks over a local MergeableStore |
| Writes | The server validates and commits the operation | Clients edit permitted fields locally. A Durable Object coordinates synchronization and operations requiring a single decision. |
| Storage | KV, or Drizzle and SQLite Durable Objects, chosen by how writes must behave | Browser persistence and a TinyBase SQLite persister in a Durable Object |
| MCP | Optional, selected oRPC procedures | Optional tools calling the same object through native RPC |

**Contract-first.** Define operations in TypeScript with `@orpc/contract` and Zod before implementing them with `@orpc/server`. This core is fixed. Transport, storage and sign-in are [building blocks](../specs/worker-applications.md#choose-the-building-blocks) that each product chooses. KV and Durable Objects are equally valid. Select the operations available to each transport. Generate OpenAPI from the published REST selection, if there is one. Share application logic and resource authorization while preserving each client's wire format. Products own their data models and migrations.

**Local-first.** Define who can read the entire synchronized dataset, which changes can merge and which decisions need the server. Use TinyBase for local queries, edits, WebSocket synchronization and persistence. Keep commands for scarce resources or global constraints narrow. This profile requires no separate CRUD API, oRPC, Drizzle or TanStack Query. An optional integration must write through the same authoritative store.

Choose contract-first when clients depend on operation semantics or the server must check most writes before accepting them. Choose local-first when independent offline edits are valuable and the synchronized data fits a common read boundary. Offline lookup alone can use a cache. Where a product needs both profiles, separate their datasets and name the owner of each write. Never let Drizzle and TinyBase independently write the same records.

## Adoption

nxdns adopts contract-first before any other product and validates the smallest kit: typed RPC and KV. Flareding is the canary for REST, MCP and a Durable Object. Start there with one existing bookmark lookup and preserve Linkding and MCP behavior. Moving Boxes RW is the local-first reference. The deployed read-only archive stays separate. OpenGym remains undecided. The [specification](../specs/worker-applications.md) defines the evidence needed for each choice.

Both profiles use the existing [Copier scaffold](../ci/adr/003-scaffolding.md), [central workflows](017-trust-protected-main.md) and [delivery model](../specs/delivery-pattern.md) as their foundation. Keep the minimal Worker available. Add profile examples after validating the corresponding product path. Share an application library only when several products need the same independently testable behavior and upgrade path. The [App Kit](../specs/app-kit.md) is that library. Its React entry also serves standalone clients on other hosts. Worker bindings, Access and Worker build tools stay behind separate entry points or in the application. [ADR-027](027-common-shell.md) decides the frontend for both profiles.

## Alternatives and consequences

- Deriving every public field from Drizzle would couple database changes to clients. Reuse validators where their semantics match. Keep OpenAPI-first available for externally owned specifications.
- Routing every local edit through oRPC would require online access or a second queue with its own conflict rules. Publishing the same mutations through unrestricted sync would bypass operation-level checks.
- Prescribing Drizzle and Durable Objects for every product would give uniform storage. It would also add migrations and an object to products that keep a few small documents. Leaving storage open costs a deliberate choice per product.
- Supporting two profiles adds separate tests for wire compatibility and replica convergence. It keeps both sets of dependencies out of applications that need only one. The decision records the target. Each product verifies adoption separately.
