# Worker applications

Use this guide for products adopting the [Worker application profile](../../docs/specs/worker-applications.md) and for changes to its scaffold. Follow the owning repository's instructions for its build and release.

1. Read [ADR-025](../../docs/adr/025-worker-applications.md) and the existing contract and compatibility tests. Identify callers and the operations each transport exposes. For a migration, capture a baseline before changing handlers.
2. Change the oRPC contract first. Keep public fields explicit. Check client imports and regenerate API references through the product's build.
3. Reuse the implementation across transports. Check permissions on the target resource. Expose a tool only by explicit opt-in. Test both discovery and a direct call to an excluded operation.
4. Test storage changes against populated data as well as a fresh object. Keep product data and credentials out of fixtures.
5. Run the relevant [acceptance checks](../../docs/specs/worker-applications.md#acceptance). Report which transports, upgrade paths and builds actually ran. Distinguish scaffold changes from fixes delivered to existing consumers.

For changes to the generator or delivery workflows, also follow the [CI guide](../repos/ci.md). Consult [documentation ownership](documentation.md) before changing architecture or instructions and [tooling rules](tooling.md) before changing tooling.
