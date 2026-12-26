# Updates of the nodes

Agreed target under [ADR-020](../adr/020-leap-hosts.md). The [dedicated edge](homelab-ingress.md#kairos-edge-profile) gets no updates until it [moves](kairos-exit.md).

## Operating system

| Time | Step |
| --- | --- |
| `updates.maintenanceWindow` in the inventory, the control plane first | `transactional-update` installs all updates into a new snapshot and creates `/run/reboot-required` |
| from the first of these times until 05:00 | Kured drains the host, restarts it and lets it take pods again |

- **One host at a time.** Kured holds a lock in the cluster. A host that does not return keeps the lock, so the other one stays up.
- **A drain that hangs** ends after 15 minutes. The host takes pods again, and Kured repeats the attempt within the window.
- **Virtual machines.** KubeVirt shuts a guest down when its pod is evicted and starts it again after the host has returned. A guest that was stopped on purpose stays stopped.

## Rollback

After a restart, `health-checker` runs our plugin `/usr/local/libexec/health-checker/homelab.py`. In a new snapshot it requires within 15 minutes that the default gateway answers and that the local kubelet is healthy. If not, the host returns to the last working snapshot and restarts.

- **The control plane is away:** a worker does not check k3s, because the agent cannot start without its server. It never rolls back for that reason.
- **The snapshot has worked before:** the plugin checks nothing. Otherwise `health-checker` would restart the host and then stop it in an emergency shell without SSH, although there is nothing to return to.
- **What returns:** the system and `/etc`. `/var` and `/usr/local` stay.
- **Afterwards:** the next night installs the same updates again. Disable `transactional-update.timer` on the host until the cause is fixed.

## k3s

The system-upgrade-controller replaces `/usr/local/bin/k3s` between 05:00 and 06:00 and restarts k3s. Pods keep running. The control plane goes first. The worker waits until the control plane reports the new version, so it is never newer than its server.

- **Patches** arrive through Renovate and merge on their own.
- **Minor versions** need the owner, one at a time and with a [backup of the database](../homelab/restore.md#capture) before. k3s migrates the database, and an older version cannot read it.
- **SELinux:** the upgrade keeps the label of the binary.

## Frozen hosts

A hardware watchdog resets a host when systemd stops reporting for a minute. [NodeConfigPolicy](platform-operator.md#node-configuration) sets it.
