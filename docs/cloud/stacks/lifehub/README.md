# LifeHub stack

OpenTofu owns the Cloudflare MCP Portal, its upstream servers, Access, the
Gateway Workers and their storage ([ADR-005](../../../adr/005-plain-tofu-delivery.md)).
Nothing reviews a plan except the human reading it.

## Flow

- **Pull request.** [`ci.yml`](https://github.com/sphr2k/cloud/blob/main/.github/workflows/ci.yml) runs
  sphr2k/ci `deploy.yml`. It leases read-only credentials from Forge, and
  tf-via-pr posts the plan to the pull request.
- **Merge.** The push to `main` applies exactly that saved plan.
- **Release.** Renovate opens a pull request with the new `release-pin.json`. It
  merges on its own if the plan just replaces `terraform_data` release markers.
  If the release's components differ from `stack.json`, the plan fails and
  names them.
- **Static assets.** `worker.assets` names the binding for the static files in
  a Worker's release. imtakt-plus ships its station index this way. Cloudflare
  passes no `ctx.access` to such a Worker, so the stack also gives it
  `ACCESS_ISSUER` and `ACCESS_AUD` to verify the Access token itself.
- **Deletions.** Any plan that deletes a provider resource fails unless the
  pull request carries the label `allow-destroy`. Retiring a Worker deletes
  its KV and R2 storage as well. Its pull request must also lift
  `prevent_destroy` in `modules/worker`.

## Files

| Path | Role |
| --- | --- |
| `config/portal.yaml` | Servers, managed and standalone Workers, bindings, secret references, cron triggers (`worker.crons`, one `cloudflare_workers_cron_trigger` per Worker) and their Cloudflare settings (Portal, Access, Worker options). |
| `stack.json` | [Differences from other stacks](../../../ci/stack-cd.md#stacks), including the components of the release and the Doppler secrets that `portal.yaml` refers to. A variable validation fails the plan if the release contains a component that `portal.yaml` does not deploy. |
| `release-pin.json` | The pinned `sphr2k/mcp` release record. |

## Adding or renaming a Worker

1. In sphr2k/mcp: the Worker code and its `config/build.yaml` entry. The release then contains the component.
2. In `cloud`: one `config/portal.yaml` entry with `cloudflare.portal: {}` for Portal membership, and its component in `stack.json`.
3. In `cloud`: a Worker behind the shared service token also needs its line in `worker_ingress` in `tofu/access.tf`.

If the release arrives first, its pull request fails. Add both entries there.

## Local plan

There is no local writer. Getting a plan means opening a pull request.
