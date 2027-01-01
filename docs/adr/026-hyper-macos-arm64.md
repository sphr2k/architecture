# ADR-026 — Maintain classic Hyper for Apple Silicon

Status: accepted

## Context

The goal is a small, familiar terminal with tabs, split panes and configurable keyboard shortcuts. The starting point is [Quine's Hyper at 4aeba7f](https://github.com/quine-global/hyper/tree/4aeba7fdc8d17b27b35a6774f61265912c685585). It uses Electron 38.6.0, which is out of support, and updates itself through Sparkle.

## Decision

Maintain an independent macOS arm64 line in `sphr2k/hyper`. Keep the React interface, xterm.js, node-pty and Hyper JSON. Use a supported major of Electron.

Use the shared [CI](../ci/architecture.md#products) at `main`, SemVer from pull request titles starting at `v0.1.0`, GitHub Releases, Homebrew for upgrades and the shared Renovate run. Remove plugins, the app updater, the import of `.hyper.js` and the code for Windows and Linux. Build in what the owner used a plugin for: Shift+Enter inserts a line break.

Build and sign on Linux. node-pty ships a prebuilt arm64 binary. clang and lld compile the two other native modules against a macOS SDK. The build downloads the SDK from [joseluisq/macosx-sdks](https://github.com/joseluisq/macosx-sdks) and checks its SHA-256. `rcodesign` signs the app ad hoc.

## Alternatives

- Vercel's Hyper uses Electron 22. Starting there would repeat migration work already present in Quine's fork.
- Hyperia adds a Rust sidecar and agent integration throughout session startup. Removing them would widen the maintenance surface.
- Shipping Quine's Hyper unchanged leaves releases and updates with upstream.
- A macOS runner could compile the modules without an SDK download and start the app, but builds would depend on scarcer runners.
- The open SDK of OSXCross has no headers for Foundation and AppKit, which one module needs.

## Consequences

The fork owns runtime support, native modules, signing and delivery. Intel, Linux and Windows get no releases. Changes from upstream can no longer be merged as they are, only ported by hand.

CI on Linux checks the architecture of the binaries but cannot start the app. The owner starts it on a Mac. The app has no V8 startup snapshot, because Electron offers no `mksnapshot` that targets macOS from Linux. The SDK mirror is unofficial. If it disappears, the modules need another source for the SDK.

See the [specification](../specs/hyper.md).
