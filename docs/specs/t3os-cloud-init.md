# T3OS on OCI with cloud-init

Agreed target under [ADR-024](../adr/024-t3os-cloud-init.md). Deployment requires independent verification. The [operations guide](../cloud/stacks/t3os/README.md) covers the running host.

| Repository | Owns |
| --- | --- |
| `t3os-remix` | Upstream pin, rules, overlay, tests, archive and its [release](../ci/architecture.md#data) |
| `cloud`, stack `t3os` | VM, network, access, cloud-init and the pinned release record |

## Stack contract

The cloud stack provisions one VM.Standard.A1.Flex instance with 2 OCPUs, 12 GiB RAM and a persistent boot volume. Before applying, verify the regional image identifier, publisher, Ubuntu Server 26.04 LTS release, ARM64 architecture and A1 compatibility. Stop if the stock image is unavailable. Record the selected image in the reviewed plan.

Keep independent state, network rules and access. Leave the existing worker, cluster credentials and routing untouched. Use Tailscale for private T3 Code access. Expose no public T3, VNC or desktop MCP listener. Keep enrollment secrets, provider logins and pairing links out of user data, state, logs and Git. Complete interactive enrollment separately.

## Product build

Maintain the remix as a self-contained Python project at the root of `t3os-remix`. Declare the Python requirement, `ast-grep-py`, YAML parser and test dependencies in `pyproject.toml`. Commit `uv.lock`. Use the same pinned Python and uv versions locally and in CI. Run checks, tests and composition through `uv run --locked` from the project directory. Fail on a missing or stale lockfile. A clean checkout must build and test without cloud credentials.

The product owns submodule validation, staging, transformations, compatibility tests and archive generation. The unprivileged build hands the archive and input metadata to the Go qualification and publication workflow under [ADR-019](../adr/019-cictl.md). Keep signing, provider access and OpenTofu deployment outside the builder. A merge that changes a shipped file releases the package `t3os-remix/t3os-bootstrap` and its signed record. Both are public: the guest downloads the package without a login, and the plan and the update run read the record from another repository.

## Compose the remix

Declare `https://github.com/pingdotgg/t3os.git` as a Git submodule in `t3os-remix`. Its mode-160000 gitlink is the only upstream pin. The builder checks the URL and the exact reviewed commit and rejects a missing, dirty or mismatched checkout. Copy only explicitly selected paths into a clean staging directory. Leave the submodule untouched.

Keep ordered YAML rules and additional files in the same repository. Load YAML as data, validate the rule schema and pass structural selectors to the native `ast-grep-py` bindings. Apply edits through the Python API. Lock any additional grammar dependencies and exercise Bash parsing and rewriting in a fixture with the locked bindings. Each rule names one path, language, structural selector and rewrite. For Bash inputs, select the relevant command, assignment or guard in context. Cover the architecture check, tool downloads and Chrome package selection. Keep the desktop and MCP logic intact. Use native format handling for configuration. Reject overlay collisions, whole-script replacements and fallback text patches.

Run rules in stable order on staged files. Require exactly one match and valid replacement offsets per rule. Reject parse errors, missing targets and ambiguous matches. Report the rule, path and count. Reparse and check postconditions after rewriting. Exercise formatting-only changes, removed and duplicated targets and a native ARM64 smoke test.

Normalize archive order, ownership, permissions and timestamps while preserving executable bits. Verify repeat builds produce the same digest. Record the gitlink, rules, overlay, Python project metadata, lockfile digest and tool versions in the build evidence. Publish only verified outputs. Bind the immutable archive digest to the reviewed plan. Test that changed inputs trigger qualification. Keep private repository credentials off the guest.

## First boot

1. Cloud-init invokes the stack bootstrap on the running guest. Check the release and architecture before making changes. Retain the OCI kernel, bootloader, storage, network, SSH host keys and cloud agent. Skip upstream disk setup, kernel overrides and hardware services. Never run the complete PC first-boot script or copy the entire root overlay.
2. Retrieve the exact bootstrap archive via the approved delivery channel. Verify its SHA-256 against the plan before extraction or execution. Stop on mismatch. The guest needs no source checkout, AST tooling or patch step.
3. Install native packages and tools. Use the composed installer with ARM64 packages or verified ARM64 downloads, including Chrome. Preserve the browser wrapper and its per-display profile selection. Check executable architecture and record installed versions.
4. Configure T3 Code as a persistent user service. Install the agent CLIs, TigerVNC, Openbox, the T3OS space manager and desktop MCP integration. Ensure user services start without an interactive login. Separate provisioning success from provider authentication and client pairing.

## Retry and recovery

Record the input revision and completed stages locally. Report the failing stage without secrets and leave readiness false on failure. Allow an explicit rerun after fixing the cause, including after interrupted downloads. Reconcile existing services and files without duplicating registrations or overwriting workspaces, credentials or user settings.

An ordinary reboot starts services without reinstalling. Updating user data alone cannot upgrade an existing host. Reapply the bootstrap explicitly with reviewed inputs for an upgrade or the previous verified revision for recovery. Check state compatibility before rollback. Require a verified backup and a reviewed recovery path before any destructive volume change.

## Acceptance

- Verify a stale lockfile fails, a clean locked build leaves the submodule unchanged and identical inputs produce byte-identical archives locally and in CI.
- Inspect the isolated OpenTofu plan and verify the running guest release, architecture, resources and retained OCI configuration.
- Exercise a mismatched archive digest and interrupted setup on a disposable guest. Verify a clean retry and a second successful run without duplicate services.
- Pair a client over Tailscale and run an authenticated coding task. Start two concurrent desktop MCP sessions. Confirm distinct displays and Chrome profiles, independent input and screenshots, and that closing one leaves the other working.
- Reboot and confirm private access, service startup and workspace persistence. Record the deployed revision, test results and resource pressure during the concurrent test. Keep operational evidence private.
