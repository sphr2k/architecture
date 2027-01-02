# App Kit

Agreed target under [ADR-025](../adr/025-worker-applications.md) for backend and contract, and under [ADR-027](../adr/027-common-shell.md) for the frontend. `app-kit` holds what several applications, including [Worker applications](worker-applications.md), need in the same form.

## Contents

| Import | Contents | Decision |
| --- | --- | --- |
| `/server` | Sign-in check, oRPC handler with origin check, common errors | ADR-025 |
| `/contract` | Shared contract parts, such as the error for a missing sign-in and pagination | ADR-025 |
| `/client` | Typed client, error for a lost sign-in | ADR-025 |
| `/react` | Common Shell, defaults for TanStack Query | ADR-027 |
| `/vite` | Opt-in Worker build configuration, separate from the browser entry | ADR-027 |
| `/testing` | Valid Access tokens and a started Worker for tests | Both |

A base `tsconfig` comes with it.

**What stays in the application:** its contracts, business logic, storage and pages. Blocking a domain belongs to nxdns. An error that every application reports the same way belongs to the kit.

**What gets in:** a part that at least two applications need with the same behavior. Until the second one uses it, its place in the kit is provisional. The kit imports nothing from an application. It adds no wrapper that only passes a library through.

Each import works on its own. An application without a user interface gets neither React nor Astryx into its bundle, and a browser bundle contains no server code.

## Sign-in check

The Worker asks one question: is this request signed in? It does not need to know how the answer comes about.

1. If Cloudflare provides `ctx.access`, the kit uses it.
2. Otherwise it verifies the token in `Cf-Access-Jwt-Assertion` itself: signature, issuer, audience and the algorithm RS256. Without configuration, nobody gets in.

The second way is needed because Cloudflare [does not pass `ctx.access` to a Worker with static assets](https://developers.cloudflare.com/workers/configuration/cloudflare-access/#ctxaccess-limitations). Applications with their own sessions or tokens supply their own check to the handler.

A refused request answers in the oRPC error format, with the codes `UNAUTHORIZED` for a missing sign-in, `FORBIDDEN` for a foreign origin and `NOT_FOUND` for an unknown operation. The client reads them like any error of a contract. Cloudflare Access can also answer before the Worker does, in a format of its own, so the client recognizes a lost sign-in by the status 401.

## Common Shell

Import `AppProvider` and `AppShell` from `@sphr2k/app-kit/react` and load `@sphr2k/app-kit/styles.css` once. The application supplies its name, home link, navigation, current location and page content. It can supply actions and a top-right avatar. Group secondary destinations in menus. Use mobile navigation on narrow screens. Default to system appearance with light and dark overrides.

Use Astryx Neutral with local fonts. Import Astryx controls and Heroicons directly. Share compositions such as PageHeader, SearchToolbar, ViewSwitcher, MasterDetail and DataTable. Product pages own forms, data, routing and actions. Preserve normal browser navigation for downloads and sign-out. Worker clients handle lost sessions, retryable query errors and mutation failures in their integration layer.

A standalone client such as NZB Cache needs only the UI peers and a static file server. No Worker plugin, Cloudflare account, Access request, binding, Worker type or server dependency may be required to install, type-check, build or render the UI. Keep host adapters outside the React import graph. Declare host-specific peers as optional. Serve the HTML fallback for client routes.

## Delivery

| Part | How it reaches an application |
| --- | --- |
| Kit | A versioned package. Renovate proposes each update. |
| React, Astryx, Heroicons and TanStack | The application installs them. The kit declares the versions it works with. Renovate groups them into one pull request. |
| Files that have to exist in the repository, such as a short `vite.config.ts` | Copier, once the [update path](worker-applications.md#bootstrap-and-later-updates) is proven |
| CI | Central workflows |

Prefer the kit over a Copier file wherever both are possible. A package update cannot conflict with local changes to a file.

## Order

1. The kit starts as the folder `app-kit` in nxdns, with the backend, contract and test parts.
2. nxdns moves its interface to the frontend stack. The Common Shell is created in the same folder.
3. `ci` learns to publish npm packages and to group the updates of the frontend stack. The folder moves to its own repository.
4. Flareding adopts the contract and the kit. Parts that it does not need in the same form go back to nxdns.
5. The Copier template is made from both applications and tested with an update to both.

Other Workers can adopt the sign-in check after that.

## Acceptance\n\n- Install the packed React entry in a clean Vite client without Cloudflare dependencies. Type-check and build it, render the shell and verify that no Access requests occur. Check that the server-only build excludes UI dependencies.

- Both applications show the Common Shell from their configuration alone, on a desktop and on a phone, in light and dark mode.
- A new section needs one entry in the configuration and its page.
- A request without a valid sign-in is refused in both ways of the check. A token for another application is refused.
- One release of the kit reaches both applications through an update pull request, without manual edits.
