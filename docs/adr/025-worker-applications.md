# ADR-025 — Define Worker application contracts in oRPC

Status: accepted

## Context

A TypeScript application on Cloudflare Workers may serve a browser, REST clients and agents. These clients often need the same operation. Maintaining a separate validator, handler and permission check for each client makes it easy to change one path and overlook another. Publishing every procedure as a tool also exposes operations that only a browser should call.

## Decision

For applications that own their API, define operations first with `@orpc/contract` and Zod. Each contract describes inputs, results, errors and relevant transport metadata. Implement it with `implement` from `@orpc/server`. Keep the contract importable without the Worker, credentials or database code.

Choose which operations each client can call. Serve REST through the OpenAPI handler, supply typed clients from the contract and register explicitly selected tools with `@orpc/mcp`. Generate the public OpenAPI document from the REST selection. Authenticate each request at its entry point. Authorize the requested action on the resource in shared application code.

Use Drizzle with SQLite Durable Objects when the application needs that storage model. The product owns its data boundaries and migrations. An internal column change must leave public schemas stable unless the product deliberately changes the contract.

Extend the existing [Copier profile](../ci/adr/003-scaffolding.md) in `ci` with an optional application variant. Keep the minimal Worker available. Use upstream libraries directly. Share delivery through [protected main](017-trust-protected-main.md) and distribute library fixes through dependency updates. Limit any future template updates to explicitly managed project files. The [application specification](../specs/worker-applications.md) defines the adoption checks.

## Alternatives

- **Derive the API from Drizzle tables.** This saves work for simple records but gives persistence changes influence over public fields, nullability and defaults. Reuse individual validators where their semantics match.
- **Author OpenAPI first.** Keep this option when another party owns the specification. For an application we own, a TypeScript contract supports direct client use and MCP metadata without a generation step before implementation.
- **Build a shared application framework.** A wrapper around every upstream library would add another API to maintain. Extract a narrowly scoped package only after multiple products need the same independently testable behavior and a common upgrade path.

## Consequences

Contract changes can be reviewed before storage and handler changes. We must test the actual protocol boundaries because types alone cannot verify routing, authorization or serialized responses. Existing client contracts remain binding during adoption. Small Workers, proxies and existing read-only products can keep their present design. This decision covers application design. [Product delivery and deployment](../specs/delivery-pattern.md) retain their existing owners.
