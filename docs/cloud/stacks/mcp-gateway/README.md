# MCP Gateway stack

OpenTofu owns the Cloudflare MCP Portal, its upstream servers, Access, the
Gateway Workers and their storage ([ADR-005](../../../adr/005-plain-tofu-delivery.md)).
Nothing reviews a plan except the human reading it.

## Flow

- **Pull request.** [`stacks.yml`](https://github.com/sphr2k/cloud/blob/main/.github/workflows/stacks.yml) runs
  sphr2k/ci `tofu-stack.yml`. It leases read-only credentials from Forge, and
  tf-via-pr posts the plan to the pull request.
- **Merge.** The push to `main` applies exactly that saved plan.
- **Release.** The autopilot commits a new `release-pin.json` to `main` and
  dispatches `stacks.yml`. A dispatched plan is applied only if it just
  replaces `terraform_data` release markers. If the release's components
  differ from `portal.yaml`, it opens a pull request instead.
- **Station index.** sphr2k/mcp `stations.yml` uploads the index to the
  configured R2 destination itself, with a Forge lease; this
  stack only owns the bucket and imtakt-plus's `STATIONS` binding.
- **Deletions.** Any plan that deletes a provider resource fails unless the
  pull request carries the label `allow-destroy`. Retiring a Worker deletes
  its KV and R2 storage as well. Its pull request must also lift
  `prevent_destroy` in `modules/worker`.

## Files

| Path | Role |
| --- | --- |
| `config/portal.yaml` | Servers, managed and standalone Workers, bindings, secret references, cron triggers (`worker.crons`, one `cloudflare_workers_cron_trigger` per Worker) and their Cloudflare settings (Portal, Access, Worker options). |
| `stack.json` | [Stack configuration](../../delivery/README.md#stacks): release and autopilot metadata. |
| `release-pin.json` | The pinned `sphr2k/mcp` release record. |
| `setup.py` | Verifies the release through `delivery.stack` and adds the Doppler secrets that `portal.yaml` refers to. |
| `tofu/provider-overlay` | Cloudflare provider patch for Portal tool overrides; `cloudflare-provider-pin.json` pins its build. |

## Adding or renaming a Worker

1. In sphr2k/mcp: the Worker code and its `config/build.yaml` entry. The release then contains the component.
2. In `cloud`: one `config/portal.yaml` entry with `cloudflare.portal: {}` for Portal membership.
3. In `cloud`: a Worker behind the shared service token also needs its line in `worker_ingress` in `tofu/access.tf`.

If the release arrives first, the autopilot opens a pull request with the new pin. Add the `portal.yaml` entry there.

## Local plan

There is no local writer. Getting a plan means opening a pull request.
