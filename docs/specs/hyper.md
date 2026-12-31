# Hyper for macOS arm64

Agreed target under [ADR-026](../adr/026-hyper-macos-arm64.md). Work is tracked in the [issues of `sphr2k/hyper`](https://github.com/sphr2k/hyper/issues).

R1 comes first. R2 to R5 and R8 follow independently, then R6. R7 uses the artifacts of R6.

## R1

[Build macOS arm64 on GitHub Actions](https://github.com/sphr2k/hyper/issues/1)

- `mise run check` runs lint, type checks, tests and packaging on pull requests and `main`, through [`product.yml`](../ci/architecture.md#products). Tools are pinned in `mise.lock`, both manifests install from frozen lockfiles.
- The build runs on Linux and on macOS with the same task. It fails unless the app, node-pty with its helper and the two compiled modules are arm64, and signs the app ad hoc.
- The owner starts the packaged app on a Mac, uses a shell, resizes the window and exits.
- Forgejo and the release jobs for other systems are gone. License notices of upstream stay.

## R2

[Upgrade Electron and rebuild native modules](https://github.com/sphr2k/hyper/issues/2)

- Upgrade Electron and, where needed, node-pty and the two compiled modules. Commit both lockfile changes where applicable.
- Start the packaged app on a Mac and verify launch, reload, window close and PTY cleanup. Record Electron, Chromium and Node versions.
- Verify HTTP(S) links open externally and terminal content cannot navigate the app window.

Check the [Electron support schedule](https://releases.electronjs.org/schedule) at merge and release time. An unsupported runtime blocks publication.

## R3

[Upgrade xterm.js and preserve classic Hyper interactions](https://github.com/sphr2k/hyper/issues/3)

- Upgrade @xterm/xterm and compatible add-ons together. Keep the existing tab bar, shortcuts and split layout.
- Exercise both split directions, focus, resize, scrollback, copy on selection, paste and zoom reset. Check configurable Option+D and Option+Shift+D.
- Test Nerd Font glyphs, combining characters, wide characters and cursor alignment across splits. Record any manual checks.

Use a sample profile with CaskaydiaCove Nerd Font Mono at 18 px. Verify the configured mappings survive restart and each split has an independent PTY. Compare the single-pane window with the baseline for added UI.

## R4

[Preserve configuration and stop automatic plugin installation](https://github.com/sphr2k/hyper/issues/4)

- Preserve existing JSON and XDG paths. Import legacy settings once, including when .hyper_plugins/local is missing. Keep originals intact.
- Test font settings, keymaps, CSS, invalid input and a second launch. Document the legacy macOS Application Support location.
- Disable automatic install and update even for inherited configs. Preserve explicit local plugin loading. Test a missing remote plugin offline.

Default to ~/.config/Hyper/hyper.json or $XDG_CONFIG_HOME/Hyper/hyper.json. Existing JSON wins. Test ~/.hyper.js with no XDG override. Document how to copy a trusted legacy file from ~/Library/Application Support/Hyper/.hyper.js before first launch. Report migration failures and preserve recoverable input.

## R5

[Remove Sparkle and upstream update services](https://github.com/sphr2k/hyper/issues/5)

- Sparkle, its appcasts and the menu item are gone with R1. Remove what remains of the update services of upstream.
- Assign a fork-specific bundle ID and document app and CLI conflicts. Keep configuration paths compatible.
- Verify clean launch and relaunch offline. Inspect packaged metadata and confirm no requests to upstream update servers.

Run the offline test with a clean shell and no user plugins. Check startup, idle and shutdown. Ignore legacy updateChannel values without rewriting the profile.

## R6

[Publish versioned arm64 artifacts on GitHub Releases](https://github.com/sphr2k/hyper/issues/6)

- `sphr2k/ci` gets a product type for macOS apps. A merge that changes the product releases a SemVer version, starting with `v0.1.0`. The release sets the version in the app. No version is written in the source.
- Each release has one ZIP for arm64, signed ad hoc, and its SHA-256.
- Developer ID signing and notarization can follow when credentials exist. `rcodesign` supports both on Linux.

## R7

[Distribute Hyper through a Homebrew cask](https://github.com/sphr2k/hyper/issues/7)

- Use a distinct cask token, arm64 restriction, exact release URL and verified SHA-256. Document the tap location and any Hyper.app or hyper CLI conflict.
- Install on a clean Mac, launch, upgrade between two releases and uninstall without deleting user configuration.
- Document rollback to a previous checksum-pinned version.

Exercise brew install, upgrade and uninstall against the published bytes. Reject a checksum mismatch. Keep the previous cask revision available for rollback.

## R8

[Configure Renovate for the fork](https://github.com/sphr2k/hyper/issues/8)

- The shared [update run](../ci/architecture.md#updates) covers the repository after its entry in the Forge policy.
- `renovate.json` groups the xterm.js packages and otherwise relies on the shared rules.
