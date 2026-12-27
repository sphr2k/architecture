# Local cluster access

Use the project kubeconfig for live checks. From the Homelab checkout, verify both context and API address before querying nodes.

```sh
export KUBECONFIG="$HOME/.kube/projects/homelab-k3s.yaml"
test -s "$KUBECONFIG" &&
  test "$(kubectl config current-context)" = "$(yq -er '.cluster.context' platform.yaml)" &&
  test "$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')" = "https://$(yq -er '.cluster.apiServerHost' platform.yaml):6443" &&
  kubectl get nodes
```

Continue only after the check passes. Keep the same environment for subsequent commands. Investigate mismatches before making changes. Leave the global current context untouched.

For first access install the pinned tools, including platformctl, with `mise install`. If the file is absent or the session has expired, use `mise run kubeconfig` once for interactive login. Follow its export instruction and repeat the check. No SSH or host bootstrap is needed.

Cloudflare OIDC uses PKCE, the groups and offline_access scopes and the OS keyring. Background requests suppress browser prompts. The task checks the OIDC-prefixed admin group binding and effective permissions. If access is denied, check membership against the rendered RBAC and avoid printing credentials or raw kubeconfigs.

The file has one context for each way to the API. All share one login.

| Context | API |
| --- | --- |
| `homelab-k3s` | The shared address of the servers. This is the default. |
| `homelab-k3s-<server>` | One certain server, for troubleshooting |
| `homelab-k3s-remote` | `https://api.<cluster.domain>`, from outside the LAN |

After a change of the servers or their addresses, run `mise run kubeconfig` again. It updates the file.

After a rebuild compare `infrastructure/server-ca.crt` with the independently verified server CA. Review a replacement in a PR. Test the new one at a separate path first with `mise run kubeconfig -- --to /path/to/new.yaml`.

## Remote access

Keep the LAN context for maintenance. Public access depends on the ingress worker and becomes unavailable during a worker drain.

Use the context `homelab-k3s-remote`. It goes through the ingress worker with its public certificate:

```sh
kubectl --context homelab-k3s-remote get nodes
```

Envoy checks the Cloudflare ID token against the Kubernetes issuer and audience and forwards the original bearer token over verified TLS. The API server authenticates it independently and applies RBAC. Missing or invalid tokens should return 401. Check `kubectl auth whoami` and an authenticated node listing before testing streaming operations.

The Radar UI at `https://radar.<cluster.domain>` uses the browser login flow. Its public route redirects `/mcp` to the UI root. Use the authenticated Homelab Cloudflare MCP Portal for Radar and Kubernetes tools. The in-cluster tunnel connects to private services. Check both server registrations in the portal after a connector restart. A healthy tunnel alone does not establish that either tool catalogue is available.

## Emergency access

An IKEv2 access on the router reaches the LAN without the cluster and its ingress. iOS and macOS need no app for it.

1. Install the profile beforehand from `https://devices.<cluster.domain>`. It contains the pre-shared key. The page is part of the cluster and not available in an emergency.
2. Turn on the VPN `Homelab Emergency`. Only the networks in `router.vpn` go through it.
3. Use the LAN addresses, for example the context `homelab-k3s` or SSH to a host.

One device can use an access at a time. The public hostname follows the address of the home connection only while the cluster runs, because external-dns updates it. If the address changed during an outage, enter the current one in the VPN settings by hand.

To rotate the key, change it in Doppler, run `platformctl apply router` through fnox and install the profile again.
