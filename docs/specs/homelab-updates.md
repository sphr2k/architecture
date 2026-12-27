# Updates of the nodes

Agreed target under [ADR-020](../adr/020-leap-hosts.md). The [dedicated edge](homelab-ingress.md#edge) follows the same path without Kured and k3s.

## Operating system

| Time | Step |
| --- | --- |
| `updates.maintenanceWindow.nodes` in the inventory, the same for all nodes | `transactional-update` installs all updates into a new snapshot and creates `/run/reboot-required` |
| from then until 05:00 | Kured drains the host, restarts it and lets it take pods again |

- **One host at a time.** Kured holds a lock in the cluster. A host that does not return keeps the lock, so the other one stays up.
- **A drain that hangs** ends after 15 minutes. The host takes pods again, and Kured repeats the attempt within the window.
- **Virtual machines.** KubeVirt shuts a guest down when its pod is evicted and starts it again after the host has returned. A guest that was stopped on purpose stays stopped.

## Rollback

After a restart, `health-checker` runs our plugin `/usr/local/libexec/health-checker/homelab.py`. In a new snapshot it requires within 15 minutes that the default gateway answers and that the local kubelet is healthy. If not, the host returns to the last working snapshot and restarts.

- **No server answers:** an agent does not check k3s, because it cannot start without a server. It never rolls back for that reason.
- **The snapshot has worked before:** the plugin checks nothing. Otherwise `health-checker` would restart the host and then stop it in an emergency shell without SSH, although there is nothing to return to.
- **What returns:** the system and `/etc`. `/var` and `/usr/local` stay.
- **Afterwards:** the next night installs the same updates again. Disable `transactional-update.timer` on the host until the cause is fixed.

## k3s

The system-upgrade-controller replaces `/usr/local/bin/k3s` between 05:00 and 06:00 and restarts k3s. Pods keep running. `platform.yaml` has the version. The servers go first, one after the other. An agent waits until all of them report the new version, so it is never newer than a server.

- **Patches** arrive through Renovate and merge on their own.
- **Minor versions** need the owner, one at a time. Kubernetes migrates stored objects, and an older version may not read them. Run `systemctl start t4-backup` first. The [way back](../homelab/restore.md#return-to-a-backup) is not tested yet.
- **SELinux:** the upgrade keeps the label of the binary.

## T4

The system-upgrade-controller replaces `/usr/local/bin/t4` between 06:00 and 07:00, one server after the other. `platform.yaml` has the version.

1. The new program replaces the old one, and T4 stops for ten seconds.
2. In this pause the other server takes over. The updated T4 therefore always returns as a follower, as its maintainers ask for.
3. The next server follows when T4 is ready again. The API of a server is away for a moment, and k3s may restart.

- **Patches** arrive through Renovate and merge on their own.
- **Minor versions** need the owner. An older T4 refuses data in a newer format.

## Frozen hosts

A hardware watchdog resets a host when systemd stops reporting for a minute. [NodeConfigPolicy](platform-operator.md#node-configuration) sets it.
