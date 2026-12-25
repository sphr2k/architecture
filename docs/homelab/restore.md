# Isolated control-plane restore drill

Start a second k3s API from the encrypted snapshot without an agent, network access, pods or access to production or GitHub. This tests datastore and CA recovery. Boot media, networking, new reconciliations and application volumes require separate tests.

## Capture

Work on a trusted machine. The database contains secrets. Keep a recoverable age identity separately. Stop on unknown origin, unavailable keys or token mismatch. Keep credentials out of Git, history and logs.

1. With umask 077, use SQLite's online backup API against the read-only server database at `/var/lib/rancher/k3s/server/db/state.db` to create a fresh temporary copy under /run. Copying the active file alone can miss WAL pages.
2. Require `PRAGMA integrity_check` to return ok. Stream a tar with the copy as `db/state.db` and the matching server token as `token` over the verified host connection. Encrypt immediately with age and store off-device. Discard failed transfers and remove the temporary copy.
3. Record the verified image digest, server address, server CA SHA-256, kube-system UID, node UIDs and Argo Application UIDs and revisions. Verify the server token against its referenced Doppler version without printing it. Preserve versions needed after rotation.

Capture the independent reference outside Git at snapshot time, with deployments and node changes paused. Never derive it from a restored instance. From the matching Homelab checkout use Bash, age, jq, mise, yq and the local wait-for helper on an ARM64 Docker host with the verified installed image cached.

```bash
set -euo pipefail
umask 077
export BACKUP="/path/to/snapshot.tar.age"
export REFERENCE="$BACKUP.tsv"
KUBECONFIG="$HOME/.kube/projects/homelab-k3s.yaml" mise run restore-check -- --reference >"$REFERENCE"
```

## Restore

Use the matching inventory, certificate and authenticated archive. Without the reference-capture flag the task talks only to the isolated API.

```bash
export IDENTITY="/path/to/age-identity"
mise run restore-check
```

The task decrypts in container tmpfs before extraction. A dummy route supports address detection without publishing a port. Compare CA, node and namespace UIDs, OIDC group binding, Argo UIDs and sync revisions. A mismatch fails the drill. Preserve production data. The Argo status reflects snapshot time. Cleanup removes the container on exit.

## Maintenance receipt

Keep the installed image pinned until confirmed boot. Set TARGET to the full intended OCI reference including SHA-256 digest.

```bash
export RECEIPT="$BACKUP.restore.json"
mise run restore-check -- --receipt "$TARGET" "$RECEIPT"
```

A new receipt requires successful comparisons and a fresh SQLite copy less than 24 hours old, based on the archived modification time before starting the test API. Existing receipts remain untouched. This verifies recovery with the installed image. Test the target boot separately.

The inventory sets `setupWithoutRestore`, so updates of the control plane do not wait for this receipt. Without that setting the updater requires it as `/usr/local/var/lib/platform-update/restore.json` (root, mode 0600), and the backup must remain fresh through update and reboot. The isolated test itself leaves the host unchanged.
