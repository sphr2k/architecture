# ADR-027 — One frontend stack and a Common Shell for Worker applications

Status: accepted

## Context

[ADR-025](025-worker-applications.md) defines how Worker applications handle operations and data. It left the frontend open. Flareding uses React and React Spectrum, nxdns uses Basecoat without a framework. Each is a good fit on its own. Together they are two patterns to learn, configure and update, and the applications look unrelated. All of them have the same operator, so a uniform result is worth more than the best choice for each one. They are small enough to rebuild.

## Decision

**One stack.** A Worker application with a user interface uses React, React Spectrum S2, TanStack Router and Vite, all in TypeScript. Contract-first data goes through TanStack Query, local-first data through the TinyBase hooks. The build is static and is served by the Worker. Nothing renders on a server.

**One Common Shell.** All applications share the frame around their pages: title bar, sidebar, user menu, routing, and the states for loading, errors and a lost sign-in. An application describes itself in a semantic configuration. It says what the application has, such as its name, sections and settings. The shell decides how that looks and behaves, on a phone too.

**Adobe provides the UI components.** Pages use React Spectrum directly. The shell does not wrap its components.

**Delivered in `worker-kit`.** The Common Shell is part of the [shared kit](../specs/worker-kit.md), next to the backend and contract helpers of ADR-025.

## Alternatives

- **A free choice per application** keeps small ones small. It also multiplies the patterns, which is the cost this decision removes.
- **Basecoat without React** suits nxdns. Flareding would have to rebuild search, tag suggestions and dialogs by hand.
- **Next.js or another server renderer** helps public pages that have to appear in search engines or load fast for strangers. These applications are private and sit behind a sign-in. A public page can reopen this question.
- **Spectrum Web Components 2** would give the same look without React. In 2.0.0-beta.8 it still lacks dialogs, select fields and toasts. Evaluate it again when 2.0 is stable.

## Consequences

- nxdns replaces its Basecoat interface. Its contract and Worker stay as they are. Charts stay on Chart.js, because React Spectrum has none.
- Small applications carry React and its updates too. Renovate groups them into one pull request.
- The look and the pace of changes depend on Adobe.
- A change to the shell reaches every application with the next update of the kit. An application that needs something special uses a slot of the shell or its own page.
