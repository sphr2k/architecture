# Isolated control-plane restore drill

Start a second k3s API from the encrypted snapshot without an agent, network access, pods or access to production or GitHub. This tests datastore and CA recovery. Boot media, networking, new reconciliations and application volumes require separate tests.

## Capture

Work on a trusted machine. The database contains secrets. Keep a recoverable age identity separately. Stop on unknown origin, unavailable keys or token mismatch. Keep credentials out of Git, history and logs.

1. Create an age key once and keep it apart from the backups.
2. Stop k3s for a moment, so the database and its log are complete, and stream both with the token. The control plane is away for a few minutes. Pods keep running.

```bash
set -o pipefail
umask 077
ssh root@"$SERVER_ADDRESS" 'systemctl stop k3s; tar -C /var/lib/rancher/k3s/server -c db token; systemctl start k3s' |
  age -r "$AGE_RECIPIENT" >"$BACKUP"
```

   Check that `age -d -i "$IDENTITY" "$BACKUP" | tar -t` lists `db/state.db` and `token`.
3. Record the k3s version, server address, server CA SHA-256, kube-system UID, node UIDs and Argo Application UIDs and revisions. Verify the server token against its referenced Doppler version without printing it. Preserve versions needed after rotation.

Capture the independent reference outside Git at snapshot time, with deployments and node changes paused. Never derive it from a restored instance. From the matching Homelab checkout use Bash, age, jq, mise, yq and the local wait-for helper on an ARM64 Docker host with the image from the k3s upgrade plan cached.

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

## Restore to the Pi

Install the host with [the same k3s version](../specs/homelab-updates.md#k3s) or a newer one of the same minor. Before k3s starts for the first time, unpack the archive as root:

```bash
age -d -i "$IDENTITY" "$BACKUP" | ssh root@"$SERVER_ADDRESS" 'mkdir -p -m 700 /var/lib/rancher/k3s/server && tar -C /var/lib/rancher/k3s/server -x'
```

The backup of a minor upgrade is the only way back: k3s migrates the database, and an older version cannot read it.
