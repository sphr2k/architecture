# Gateway OpenTofu root

The private backend stores state in R2 with
S3 object locking. `deploy.yml` leases short-lived state and Cloudflare credentials
from Forge, and `setup` in [`../stack.json`](https://github.com/sphr2k/cloud/blob/main/stacks/lifehub/stack.json) names the Doppler secrets. Plans and applies run only in
the Gateway pipeline ([`../README.md`](../README.md)).

## Workers

- **Declaration.** A managed server or a standalone `workers:` entry in
  `config/portal.yaml` is the whole declaration. Worker settings that differ
  from the defaults go under its `cloudflare.worker`.
- **Bindings** come from `vars`, `services`, `kv`, `r2` and `secrets` in
  `portal.yaml`. Secret values come from the configured Doppler environment under the
  `env` name. The plan shows the bindings without values; a secret rotation
  shows as a changed `secrets` hash.
- **Release.** Every Worker is one call of
  [`modules/worker`](https://github.com/sphr2k/cloud/blob/main/modules/worker/main.tf). Its `terraform_data.release`
  is replaced when the component reference, bindings or secrets change. The
  provisioner runs [`cictl deploy`](../../../../ci/stack-cd.md#rollout), which uploads the verified
  Build Output as a new version and deploys it to all traffic. The health check
  follows from `auth.type`. A Worker with a container also declares `container` and
  can name the tools that a new version must have in `requiredTools`. Workers with
  `auth.type: internal` deploy before the others, which call them. A failed release taints the resource and is retried by the next
  apply. Cloudflare keeps prior versions.
- **Storage.** KV namespaces and R2 buckets are created from the declared
  bindings. Removing the last binding of a bucket or namespace deletes it.
  That needs the `allow-destroy` label.

## Upstreams and Portal

- **First sync can fail and stay failed.** A new upstream is synced right after
  its Worker and Access application are created. If the first sync hits a
  not-yet-routable workers.dev host (`error code: 1042`), the server stays in
  status `error`. `server_sync` syncs it again for about three minutes and
  then fails the apply. Read the status with `cf mcp servers read <id>`; the next
  apply tries again and completes the Portal mapping.

- **Private servers.** Servers in the homelab are reached through the tunnel in
  `tofu/tunnel.tf`, apart from the tunnel of the privileged Homelab portal
  (`stacks/homelab-mcp`). A new one needs a hostname route there, an entry with
  `cloudflare.server.secure_web_gateway: true`, and an egress rule for
  `lifehub-tunnel` in sphr2k/homelab.

Each server entry in `config/portal.yaml` is also its Portal upstream. OpenTofu
derives it:
- **Server:** name, description, hostname and credentials. A managed Worker gets
  `https://<worker>.<subdomain>.workers.dev<path>` with the Access service-token
  headers; an external server uses `url` and its `auth`.
- **Access app:** `upstream-<id>` with the server policy.
- **Portal member:** only when the entry has `cloudflare.portal`. `{}` means a
  default member; `updated_tools` overrides tool descriptions.

`cloudflare.server`, `cloudflare.access` and `cloudflare.portal` hold only the
values that differ from these defaults. An existing Access app needs its `id`.
The top-level `cloudflare:` block holds the account, shared Access objects,
the Portal and servers or apps without an entry.

Cloudflare cannot change an upstream's `hostname` or `auth_type` in place.
Switch by adding a new server ID, moving the Portal member and the Access key
(`cloudflare.access.key`), and deleting the old server with `allow-destroy`.
The Portal uses the server ID as the tool prefix.
