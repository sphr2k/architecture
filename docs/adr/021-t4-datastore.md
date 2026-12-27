# ADR-021 — Keep the cluster state in T4 with two k3s servers

Status: accepted

## Context

The Raspberry Pi ran the only k3s server, with SQLite on its SD card. The card stalled for seconds at a time, so controllers lost their leases and restarted. Without the Pi there was no API. etcd cannot improve this with two hosts, because it needs a majority and loses it with the first failure.

## Decision

Both hosts are k3s servers. Each one runs [T4](https://github.com/t4db/t4) as its own service, and k3s uses it as an external etcd. T4 keeps the state on both disks and in an R2 bucket. A lock object in the bucket decides which T4 leads, so two servers are enough.

- **T4 stays outside k3s.** k3s contains T4 as well, but k3s 1.36 has version 1.7.1. That one can [lose confirmed writes](https://github.com/t4db/t4/issues/484) when a leader restarts with an empty disk. An own service also gets its updates independently of k3s.
- **T4 always runs with the bucket.** The T4 inside k3s lost confirmed writes after a crash when it had none.
- **The leader renews its lock every 20 minutes** instead of every 20 seconds. With the default, both API servers stopped after about a minute without the bucket.
- **Both servers copy the state to a second bucket every night.** The copies are encrypted, and a lock in R2 keeps them for 30 days, also against the key of the servers. The bucket of T4 cannot have a lock, because T4 overwrites and deletes objects there.
- **keepalived moves one address between the servers.** Clients use it for the API. It leaves a server when its k3s stops answering, and it does not return by itself. Cilium knows both real addresses.
- **The Pi keeps its taint.** It is a full server but runs only selected system pods.

## Alternatives

- **SQLite with backups.** Simple and proven, but one host decides over the API.
- **etcd with a third member on the edge.** Proven, but it needs a second tunnel, and the edge has 1 GB of memory.
- **NATS JetStream.** It also needs three members, and by default it confirms writes before they are on the disk.

## Consequences

- With both servers up, a write waits for both disks. The slower one sets the pace.
- With one server left, every write waits for R2. Without internet, its API then stops until the connection is back. Pods keep running.
- With both servers up, the API works without internet for up to an hour.
- A server that does not know the leader waits up to an hour for a dead one. [Someone has to remove the lock](../homelab/restore.md#remove-the-lock-of-a-dead-leader) to shorten that.
- The bucket of T4 holds the current state, not its history. A [backup](../homelab/restore.md#return-to-a-backup) brings back an older one.
- T4 is young and has few maintainers. The way back is a copy of its keys into SQLite or etcd, in the same way as the move to T4.

This changes the single server in [ADR-007](007-local-homelab-platform.md). [homelab#216](https://github.com/sphr2k/homelab/issues/216) has the tests.
