# Recover the servers

Both k3s servers run [T4](../adr/021-t4-datastore.md). The state of the cluster is on both disks and in an R2 bucket. A second bucket has a copy of every night. Volumes of applications are not part of either and need their own backup.

Run `systemctl status t4 k3s` on a server first. `curl -s http://127.0.0.1:3381/readyz` answers when T4 is ready, and `curl -s http://127.0.0.1:3381/metrics | grep ^t4_role` shows which server leads.

## What needs someone

| Case | What happens | What to do |
| --- | --- | --- |
| One server fails, the other one keeps running | The other one leads after a few seconds and takes the address of the API. Every write waits for R2. | Repair the server. Until then, the API also stops without internet. |
| Both servers restart, for example after a power failure | Both return by themselves | Nothing |
| No internet, both servers run | The API works for up to an hour | Nothing |
| No internet and only one server runs | The API stops until the internet is back. Pods keep running. | Nothing |
| A server returns with an empty disk | T4 loads the state from the other server or the bucket | [Provision it](bootstrap.md#provision-a-node) like a new one |
| The leader is gone for good and the other server has restarted since | The other server waits up to an hour | [Remove the lock](#remove-the-lock-of-a-dead-leader) |
| Something important was deleted, or a minor upgrade of k3s failed | Nothing by itself | [Return to a backup](#return-to-a-backup) |
| Both disks are empty | The first server waits up to an hour, then loads everything from the bucket | [Remove the lock](#remove-the-lock-of-a-dead-leader) |

## Remove the lock of a dead leader

The leader renews an object in the bucket every 20 minutes and may lead for an hour after that. A server that has not heard this leader itself has to assume that it is still alive. Its log then says `leader may still be serving`.

1. Make sure that the old leader is off and stays off. With two leaders at the same time, confirmed writes could be lost.
2. Delete `k3s/leader-lock` in the bucket, in the dashboard of Cloudflare or with Wrangler:

   ```sh
   npx wrangler r2 object delete "$BUCKET/k3s/leader-lock" --remote
   ```

3. The server takes over at its next attempt, within about half a minute. Check `journalctl -u t4` for `elected leader`, then the API.
4. If the old leader returns later, it joins as a follower.

Never delete other objects below `k3s/`. They are the state of the cluster.

## Return to a backup

Every server copies the latest checkpoint of T4 to `$BUCKET-backup` at 02:00. R2 refuses to delete or overwrite a copy for 30 days and removes it after 31. `systemctl start t4-backup` makes one by hand, for example before a minor upgrade of k3s.

Changes made after the copy are lost. A copy was decrypted and unpacked, but no cluster was started from one yet.

1. Download the copy from the dashboard of Cloudflare. Its name has the time in UTC and the server.
2. Decrypt it with `T4_BACKUP_AGE_KEY` from Doppler. The file has all Secrets of the cluster.

   ```sh
   age -d -i "$KEY_FILE" "$COPY" | tar -xzf -
   ```

3. Stop `k3s` and `t4` on both servers.
4. In `t4.service`, change `--s3-prefix` to a new one. With the old one, T4 replays all later changes. `t4-backup.service` needs the same prefix. Apply it to both hosts.
5. Empty `/var/lib/private/t4` on both servers. Put the content of `data` there on one of them.
6. After a failed upgrade, install the old version of k3s on both servers.
7. Start `t4` and then `k3s` on the server with the data. When its API answers, start the other one. It loads the state by itself.
8. Restart Cilium and the controllers, because the revision numbers went back.

## Reach one API directly

`apiServerHost` is an address that keepalived moves between the servers. `ip -br addr` on a server shows whether it has it, and `journalctl -u keepalived` shows why. To use a certain server, name its address:

```sh
kubectl --server "https://$SERVER:6443" get nodes
```

## Limits

- **The bucket of T4 is no backup against mistakes.** It follows every change, so a deleted object is gone there as well. Manifests come back from Git, secrets from Doppler, everything else from a [backup](#return-to-a-backup).
- **Nobody has tried the way back from a minor upgrade of k3s.** It is the same as returning to a backup.
- `mise run restore-check` in the Homelab repository only reads archives of the old SQLite database.
