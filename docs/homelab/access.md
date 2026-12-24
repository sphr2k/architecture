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

For first access install the pinned tools with `mise install` and provide a verified platformctl binary and access to the configured Doppler references. If the file is absent or the session has expired, use `mise run kubeconfig` once for interactive login. Follow its export instruction and repeat the check. No SSH or host bootstrap is needed.

Cloudflare OIDC uses PKCE, the groups and offline_access scopes and the OS keyring. Background requests suppress browser prompts. The task checks the OIDC-prefixed admin group binding and effective permissions. If access is denied, check membership against the rendered RBAC and avoid printing credentials or raw kubeconfigs.

After a rebuild compare `infrastructure/server-ca.crt` with the independently verified server CA. Review a replacement in a PR. Preserve a conflicting local kubeconfig by testing a separate path with `mise run kubeconfig -- --output /path/to/new.yaml`.

## Remote access

Keep the LAN context for maintenance. Public access depends on the ingress worker and becomes unavailable during a worker drain.

For a separate remote kubeconfig, copy the project context and its existing OIDC exec user into a private file. Replace the entire cluster connection object with a single `server` field set to `https://api.<cluster.domain>`. Use system roots for the public certificate. Keep the LAN CA in the original file. Select the remote file explicitly with `kubectl --kubeconfig`.

Envoy checks the Cloudflare ID token against the Kubernetes issuer and audience and forwards the original bearer token over verified TLS. The API server authenticates it independently and applies RBAC. Missing or invalid tokens should return 401. Check `kubectl auth whoami` and an authenticated node listing before testing streaming operations.

The Radar UI at `https://radar.<cluster.domain>` uses the browser login flow. Its public route redirects `/mcp` to the UI root. Use the authenticated Homelab Cloudflare MCP Portal for Radar and Kubernetes tools. The in-cluster tunnel connects to private services. Check both server registrations in the portal after a connector restart. A healthy tunnel alone does not establish that either tool catalogue is available.
