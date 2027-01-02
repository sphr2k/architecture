# ADR-027 — One frontend stack and a Common Shell for Worker applications

Status: accepted

## Context

[ADR-025](025-worker-applications.md) defines two data profiles. Their dashboards and standalone tools such as the NZB cache need the same navigation and visual language. A static client can run behind any HTTP server.

## Decision

Use React 19, TypeScript, Vite, Astryx Neutral and Heroicons. Worker applications use TanStack Router, TanStack Query for contract-first data and TinyBase hooks for local-first data. A standalone client can supply its own routing and data layer.

Provide the Common Shell through [App Kit](../specs/app-kit.md). The application supplies navigation, current location, optional actions and avatar. The shell owns top navigation, responsive layout and theme. Import primitives from Astryx and icons from Heroicons directly. Keep shared compositions in the kit.

The `/react` entry works with plain Vite. Its JavaScript, styles and declarations must work without Cloudflare packages, bindings, Access endpoints or Worker configuration. An application adapts its own session to the UI.

## Alternatives

Maintaining a Web Component port would duplicate upstream behavior and accessibility work. Re-exporting the primitive library adds an upgrade boundary without adding shared behavior.

## Consequences

Serve the static build from a Worker or another host. Bundle the fonts locally. Migrate existing dashboards incrementally and preserve their contracts, sign-in checks and deep links. nxdns keeps Chart.js. Verify both a Worker client and a standalone client before releasing the shared shell.
