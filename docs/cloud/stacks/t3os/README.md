# T3OS host

A coding host with T3 Code and a virtual desktop for each agent session, on Oracle's stock image of Ubuntu 26.04 for ARM64. See [ADR-024](../../../adr/024-t3os-cloud-init.md) and its [specification](../../../specs/t3os-cloud-init.md).

The repository `t3os-remix` builds the archive that the host installs. The stack `t3os` in `cloud` owns the VM, its network, the bastion and the pinned release.

## First boot

Cloud-init runs `t3os-bootstrap` with the release of the reviewed plan. `journalctl -fu t3os-firstboot` shows the setup. `/var/lib/t3os` has the log of each step, `revision` and `versions.txt`. The host is ready when `/var/lib/t3os/done` exists and it has restarted once.

If the setup fails, `sudo systemctl restart t3os-firstboot` repeats only the steps that are not done.

Afterwards, a person signs in once, in a [shell through the bastion](#open-a-shell):

```sh
sudo tailscale up --operator=ubuntu
/usr/local/lib/t3os/desktop-user local   # shares the main screen in the tailnet
t3 pair --tailscale
```

### Codex through CLIProxy

Codex uses a CLIProxy instead of its own login. A new VM needs this once. Add to `~/.codex/config.toml`, with mode 0600 because it has the key:

```toml
# Above the first table
model = "codex/gpt-6.2-sol"
model_provider = "cliproxy"

[model_providers.cliproxy]
name = "CLIProxy"
base_url = "https://<proxy>/v1"
wire_api = "responses"
experimental_bearer_token = "…" # `mise run info` in the private repository of the proxy shows address and key
```

Then stop `t3code`, set the providers in `~/.t3/userdata/settings.json` and start it again:

```json
"providerInstances": {
  "codex": {"driver": "codex", "displayName": "Codex (CLIProxy)", "enabled": true, "config": {"binaryPath": "/home/ubuntu/.local/bin/codex"}},
  "claudeAgent": {"driver": "claudeAgent", "enabled": false}
}
```

## Change the release

A merge in `t3os-remix` publishes a release, and Renovate opens a pull request that moves `release-pin.json` of the stack to it. A new archive changes the output `bootstrap`, so that pull request waits for the label [`allow-changes`](../../../ci/stack-cd.md). The pin only decides what a **new** VM installs. OpenTofu ignores changed user data, so a merge neither replaces nor restarts the running host.

To bring another release to the running host, or the last one back:

1. Close all agent screens.
2. Take the reference from the output `bootstrap` in the plan of the stack.
3. Run `sudo t3os-bootstrap ghcr.io/sphr2k/t3os-remix/t3os-bootstrap@sha256:…` on the host. It checks the digest, runs every step again and restarts the host.

Workspaces, logins and `/etc/t3os/firewall.nft` stay. `/var/lib/t3os/revision` then has the new digest.

## Open a shell

In the tailnet, use `ssh ubuntu@t3os`. Before the host has joined it, or if Tailscale fails, go through the OCI bastion from a checkout of `cloud`:

```sh
mise run t3os-ssh
mise run t3os-ssh journalctl -fu t3os-firstboot
```

This needs the `oci` CLI with a login that may use the bastion, and your own SSH key.
