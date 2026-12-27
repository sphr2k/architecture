# Recover the servers

Both k3s servers run [T4](../adr/021-t4-datastore.md). The state of the cluster is on both disks and in an R2 bucket. Volumes of applications are not part of it and need their own backup.

Run `systemctl status t4 k3s` on a server first. `curl -s http://127.0.0.1:3381/readyz` answers when T4 is ready, and `curl -s http://127.0.0.1:3381/metrics | grep ^t4_role` shows which server leads.

## What needs someone

| Case | What happens | What to do |
| --- | --- | --- |
| One server fails, the other one keeps running | The other one leads after a few seconds. Every write waits for R2. | Repair the server. Until then, the API also stops without internet. |
| Both servers restart, for example after a power failure | Both return by themselves | Nothing |
| No internet, both servers run | The API works for up to an hour | Nothing |
| No internet and only one server runs | The API stops until the internet is back. Pods keep running. | Nothing |
| A server returns with an empty disk | T4 loads the state from the other server or the bucket | [Provision it](bootstrap.md#provision-a-node) like a new one |
| The leader is gone for good and the other server has restarted since | The other server waits up to an hour | [Remove the lock](#remove-the-lock-of-a-dead-leader) |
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

## Reach the other API

`apiServerHost` names one server. While that one is away, use the address of the other one:

```sh
kubectl --server "https://$OTHER_SERVER:6443" get nodes
```

## Limits

- **The bucket is no backup against mistakes.** It follows every change, so a deleted object is gone there as well. Manifests come back from Git, secrets from Doppler.
- **There is no tested way back from a minor upgrade of k3s.** The old procedure stopped k3s and copied its SQLite file, which no longer exists.
- `mise run restore-check` in the Homelab repository only reads archives of the old SQLite database.
