# MCP Gateway stack

OpenTofu owns the Cloudflare MCP Portal, its upstream servers, Access, the
Gateway Workers and their storage ([ADR-005](../../../adr/005-plain-tofu-delivery.md)).
Nothing reviews a plan except the human reading it.

## Flow

- **Pull request.** [`gateway.yml`](https://github.com/sphr2k/cloud/blob/main/.github/workflows/gateway.yml) runs
  sphr2k/ci `tofu-stack.yml`. [`setup.py`](https://github.com/sphr2k/cloud/blob/main/stacks/mcp-gateway/setup.py) obtains read-only Forge
  leases, and tf-via-pr posts the plan to the pull request.
- **Merge.** The push to `main` applies exactly that saved plan.
- **Release.** The autopilot commits a new `release-pin.json` to `main` and
  dispatches the pipeline. A dispatched plan is applied only if it just
  replaces `terraform_data` release markers. If the release's components
  differ from `portal.yaml`, it opens a pull request instead.
- **Station index.** sphr2k/mcp `stations.yml` uploads the index to the
  configured R2 destination itself, with a Forge lease; this
  stack only owns the bucket and imtakt-plus's `STATIONS` binding.
- **Deletions.** Any plan that deletes a provider resource fails unless the
  pull request carries the label `allow-destroy`. Retiring a Worker deletes
  its KV and R2 storage as well.

## Files

| Path | Role |
| --- | --- |
| `config/portal.yaml` | Servers, managed and standalone Workers, bindings, secret references, cron triggers (`worker.crons`, one `cloudflare_workers_cron_trigger` per Worker) and their Cloudflare settings (Portal, Access, Worker options). |
| `stack.json` | Autopilot discovery metadata (`releaseRepository`, `pinFile`, `workflow`, `portalConfig`). |
| `release-pin.json`, `release-policy.json` | The pinned `sphr2k/mcp` release record and the rules every component must meet; `setup.py` passes them to `delivery.verify_pin`. |
| `setup.py` | Declarative stack entrypoint delegating to `delivery.verify_pin` and `delivery.stack_setup`. |
| `deliver.py` | Compatibility entrypoint for `terraform_data.release`, delegating to `delivery.cloudflare_worker`. |
| `tofu/provider-overlay` | Cloudflare provider patch for Portal tool overrides; `cloudflare-provider-pin.json` pins its build. |

## Adding or renaming a Worker

1. In sphr2k/mcp: the Worker code and its `config/build.yaml` entry. The release then contains the component.
2. In this repository: one `config/portal.yaml` entry with `cloudflare.portal: {}` for Portal membership.

If the release arrives first, the autopilot opens a pull request with the new pin. Add the `portal.yaml` entry there.

## Local plan

There is no local writer. Getting a plan means opening a pull request.
