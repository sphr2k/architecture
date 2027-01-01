# Worker kit

Agreed target under [ADR-025](../adr/025-worker-applications.md) for backend and contract, and under [ADR-027](../adr/027-common-shell.md) for the frontend. `worker-kit` holds what several [Worker applications](worker-applications.md) need in the same form.

## Contents

| Import | Contents | Decision |
| --- | --- | --- |
| `/server` | Sign-in check, oRPC handler with origin check, common errors | ADR-025 |
| `/contract` | Shared contract parts, such as the error for a missing sign-in and pagination | ADR-025 |
| `/client` | Typed client, handling of a lost sign-in, defaults for TanStack Query | Both |
| `/react` | Common Shell | ADR-027 |
| `/vite` | Complete Vite configuration, including the plugin and the special cases that React Spectrum needs | ADR-027 |
| `/testing` | Valid Access tokens and a started Worker for tests | Both |

A base `tsconfig` comes with it.

**What stays in the application:** its contracts, business logic, storage and pages. Blocking a domain belongs to nxdns. An error that every application reports the same way belongs to the kit.

**What gets in:** a part that at least two applications need with the same behavior. Until the second one uses it, its place in the kit is provisional. The kit imports nothing from an application. It adds no wrapper that only passes a library through.

Each import works on its own. An application without a user interface gets neither React nor Spectrum into its bundle, and a browser bundle contains no server code.

## Sign-in check

The Worker asks one question: is this request signed in? It does not need to know how the answer comes about.

1. If Cloudflare provides `ctx.access`, the kit uses it.
2. Otherwise it verifies the token in `Cf-Access-Jwt-Assertion` itself: signature, issuer, audience and the algorithm RS256. Without configuration, nobody gets in.

The second way is needed because Cloudflare [does not pass `ctx.access` to a Worker with static assets](https://developers.cloudflare.com/workers/configuration/cloudflare-access/#ctxaccess-limitations). Applications with their own sessions or tokens supply their own check to the handler.

A refused request answers in the oRPC error format, with the codes `UNAUTHORIZED` for a missing sign-in, `FORBIDDEN` for a foreign origin and `NOT_FOUND` for an unknown operation. The client reads them like any error of a contract. Cloudflare Access can also answer before the Worker does, in a format of its own, so the client recognizes a lost sign-in by the status 401.

## Common Shell

The configuration is semantic. It names what exists and contains no sizes, colors or positions.

```tsx
export const app = defineApp({
  name: "nxdns",
  icon: Shield,
  sections: [
    { path: "/devices", label: "Devices", icon: Devices, page: DevicesPage },
    { path: "/logs", label: "Logs", icon: Activity, page: LogsPage },
  ],
  settings: SettingsPage,
  signIn: access(),
});
```

The example shows the intent. The implementation settles the exact names.

| Configuration | What the shell makes of it |
| --- | --- |
| Name and icon | Title bar, browser tab |
| Sections | Sidebar, routes, links, page title and the active entry. The sidebar can collapse to icons. |
| Primary action, optional | One prominent button, such as adding a bookmark |
| Settings, optional | Entry in the user menu |
| Sign-in | User menu at the top right with the name and the logout, and the message after a lost sign-in |

Without any configuration, the shell provides light and dark mode, the mobile layout, toasts, and the states for loading and errors.

**Slots** take what a configuration cannot express. The first one is the search in the title bar, which Flareding needs. Add a slot when an application needs it, and an option only when two do.

**Pages** are ordinary React with React Spectrum. The configuration never describes their content, such as tables or forms.

## Delivery

| Part | How it reaches an application |
| --- | --- |
| Kit | A versioned package. Renovate proposes each update. |
| React, React Spectrum and TanStack | The application installs them. The kit declares the versions it works with. Renovate groups them into one pull request. |
| Files that have to exist in the repository, such as a short `vite.config.ts` | Copier, once the [update path](worker-applications.md#bootstrap-and-later-updates) is proven |
| CI | Central workflows |

Prefer the kit over a Copier file wherever both are possible. A package update cannot conflict with local changes to a file.

## Order

1. The kit starts as the folder `worker-kit` in nxdns, with the backend, contract and test parts.
2. nxdns moves its interface to the frontend stack. The Common Shell is created in the same folder.
3. `ci` learns to publish npm packages and to group the updates of the frontend stack. The folder moves to its own repository.
4. Flareding adopts the contract and the kit. Parts that it does not need in the same form go back to nxdns.
5. The Copier template is made from both applications and tested with an update to both.

Other Workers can adopt the sign-in check after that.

## Acceptance

- Both applications show the Common Shell from their configuration alone, on a desktop and on a phone, in light and dark mode.
- A new section needs one entry in the configuration and its page.
- A request without a valid sign-in is refused in both ways of the check. A token for another application is refused.
- One release of the kit reaches both applications through an update pull request, without manual edits.
