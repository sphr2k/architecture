# Worker applications

Use this guide for products adopting either [Worker application profile](../../docs/specs/worker-applications.md) and for changes to the scaffold. Follow the owning repository's instructions for its build and release.

1. Read [ADR-025](../../docs/adr/025-worker-applications.md). Identify the product's chosen profile, dataset boundary, callers and write authority. Preserve the current behavior of undecided products. For a migration, capture a baseline first.
2. **Contract-first.** Choose the [building blocks](../../docs/specs/worker-applications.md#choose-the-building-blocks) first and add no others. KV is as valid as a Durable Object. Define the oRPC contract before the handler. Select public operations explicitly. Check client imports, protocol compatibility and generated references. Take the [nxdns reference](../../docs/specs/worker-applications.md#nxdns-reference) for a product with only its own dashboard and the [Flareding canary](../../docs/specs/worker-applications.md#flareding-canary) for existing REST or MCP clients.
3. **Local-first.** Define the [replication boundary and conflict rules](../../docs/specs/worker-applications.md#local-first) before implementing edits. Check which fields clients can write directly and which operations require the object. Test disconnected clients, reconnect, rejected writes and persistence after eviction. Keep optional commands on the same store.
4. For either profile, verify resource permissions and any MCP tool selection. Exercise direct calls as well as discovery. Test storage changes against populated data and a fresh object. Keep product data and credentials out of fixtures.
5. Run the relevant [acceptance checks](../../docs/specs/worker-applications.md#acceptance). Report which transports, upgrade paths and builds actually ran. Distinguish scaffold changes from fixes delivered to existing consumers.

For changes to the generator or delivery workflows, also follow the [CI guide](../repos/ci.md). Consult [documentation ownership](documentation.md) before changing architecture or instructions and [tooling rules](tooling.md) before changing tooling.
