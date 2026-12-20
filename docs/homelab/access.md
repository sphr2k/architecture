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
