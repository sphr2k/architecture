# T3OS on OCI with cloud-init

Agreed target under [ADR-024](../adr/024-t3os-cloud-init.md). Deployment requires independent verification.

## Stack contract

The cloud stack provisions one VM.Standard.A1.Flex instance with 2 OCPUs, 12 GiB RAM and a persistent boot volume. Before applying, verify the regional image identifier, publisher, Ubuntu Server 26.04 LTS release, ARM64 architecture and A1 compatibility. Stop if the stock image is unavailable. Record the selected image in the reviewed plan.

Keep independent state, network rules and access. Leave the existing worker, cluster credentials and routing untouched. Use Tailscale for private T3 Code access. Expose no public T3, VNC or desktop MCP listener. Keep enrollment secrets, provider logins and pairing links out of user data, state, logs and Git. Complete interactive enrollment separately.

## Upstream source

Declare `https://github.com/pingdotgg/t3os.git` as a Git submodule in cloud. Read the mode-160000 gitlink from the reviewed cloud commit when preparing the plan. Validate the URL and pass the full commit ID and reviewed patches through cloud-init. The VM only needs public upstream access. Keep the private cloud checkout and its credentials off the guest.

Update the gitlink through a PR. CI checks out the recorded revision, rejects a missing, dirty or mismatched submodule and tests the patches on a disposable copy. Verify that changing the gitlink changes the planned bootstrap revision. Never resolve a moving branch at boot or maintain a second lock file.

## First boot

1. Cloud-init invokes the stack bootstrap on the running guest. Check the release and architecture before making changes. Retain the OCI kernel, bootloader, storage, network, SSH host keys and cloud agent. Skip upstream disk setup, kernel overrides and hardware services. Never run the complete PC first-boot script or copy the entire root overlay.
2. Install Git from Ubuntu. Fetch the exact upstream commit over HTTPS into a temporary working directory and check it out detached. Verify HEAD against the full commit ID supplied by the plan before executing upstream code. Select files explicitly and check all local patches before applying them. Fail on missing files, revision mismatch or incompatible patches.
3. Install native packages and tools. Replace the x86-only tool installer paths with ARM64 packages or verified ARM64 downloads, including Chrome. Preserve the browser wrapper and its per-display profile selection. Check executable architecture and record installed versions.
4. Configure T3 Code as a persistent user service. Install the agent CLIs, TigerVNC, Openbox, the T3OS space manager and desktop MCP integration. Ensure user services start without an interactive login. Separate provisioning success from provider authentication and client pairing.

## Retry and recovery

Record the input revision and completed stages locally. Report the failing stage without secrets and leave readiness false on failure. Allow an explicit rerun after fixing the cause, including after interrupted downloads. Reconcile existing services and files without duplicating registrations or overwriting workspaces, credentials or user settings.

An ordinary reboot starts services without reinstalling. Updating user data alone cannot upgrade an existing host. Reapply the bootstrap explicitly with reviewed inputs for an upgrade or the previous verified revision for recovery. Check state compatibility before rollback. Require a verified backup and a reviewed recovery path before any destructive volume change.

## Acceptance

- Inspect the isolated OpenTofu plan and verify the running guest release, architecture, resources and retained OCI configuration.
- Exercise a mismatched commit ID and interrupted setup on a disposable guest. Verify a clean retry and a second successful run without duplicate services.
- Pair a client over Tailscale and run an authenticated coding task. Start two concurrent desktop MCP sessions. Confirm distinct displays and Chrome profiles, independent input and screenshots, and that closing one leaves the other working.
- Reboot and confirm private access, service startup and workspace persistence. Record the deployed revision, test results and resource pressure during the concurrent test. Keep operational evidence private.
