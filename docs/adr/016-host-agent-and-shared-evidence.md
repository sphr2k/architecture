# ADR-016 — One host agent, one operator CLI, one evidence package

Status: accepted. The OpenTofu provider for Quadlets and the Podman host parts are [retired](#retired-podman-hosts).

## Context

Three implementations verify signatures in `platform`. ImageGuard in platform-agent uses the cosign and sigstore Go modules. Kairos updates in platformctl start the external programs `gh` and `oras`. The obsolete host-service commands start `cosign`. Every host image carries platformctl, `gh` and `oras` only for its updates, about 250 MB in total.

ImageGuard should also protect a future Podman and Quadlet host without Kubernetes. Its core currently uses the Kubernetes API types and fixed k3s paths. Adding a verifying hook to platformctl for that host would create another overlap.

## Decision

Where a program runs decides what it contains.

| Program | Runs on | Responsibility |
| --- | --- | --- |
| platform-agent | Every managed host | Verify containers in the OCI hook, verify and apply Kairos updates. On k3s nodes also the daemon with the NRI plugin and the operator socket. |
| platformctl | Workstation and CI | Everything an operator does from outside. It is not installed on hosts. |
| OpenTofu provider (retired) | CI | Write ImageGuard policy, Quadlets and secrets to a host without Kubernetes. The third-party provider `savely-krasovsky/quadlet` with an overlay from `platform`. |
| platform-operator | Cluster | Reconcile Kubernetes policies, as in [ADR-014](014-platform-operator.md). |

The agent is one binary with several modes. The hook needs no running daemon, so the Podman host ran none.

**One evidence package.** Platform programs and CI share the versioned Go module `github.com/sphr2k/ci/evidence` under [ADR-019](019-cictl.md). The module returns verified claims. Each caller owns its policy.

1. oras-go resolves tags and fetches manifests and referrers.
2. cosign verifies signatures and attestations and returns the verified claims: signer workflow and revision, runner environment, source commit and ref, run invocation and predicate.
3. Callers apply their own rules to these claims. ImageGuard policy and Kairos approval stay separate rule sets with their current strictness.

The shared verifier does not start `gh`, `oras` or `cosign`. Signatures in the older cosign tag format use the registry client that cosign brings along. Everything else uses oras-go. Failures carry a stable reason, such as a missing signature, wrong signer or unavailable registry.

**ImageGuard on the host.** The core owns neutral policy types. `ImageGuardPolicy` converts into them. The compiled policy file on the host is the interface. platformctl writes the first policy of a node. After that, platform-operator is the only writer. An image resolver maps a container ID in containerd to repository and digest. containerd receives the hook through NRI.

## Alternatives

- **platformctl as the hook.** It duplicates the agent and keeps 200 MB on each host.
- **containerd on the container host.** Its NRI support covers only containers created through CRI. Quadlet needs Podman.
- **A host that pulls its own desired state.** It adds a reconciler to operate. OpenTofu already owns delivery under [ADR-005](005-plain-tofu-delivery.md).
- **An own OpenTofu provider.** It could use an SSH key limited to platform-agent instead of root access. File transfer, ownership, drift and recovery already work in the existing provider, and the overlay adds the image check before a change.
- **The existing provider without changes.** It stops the running container before the hook rejects the new image.
- **Embedding the external programs.** It hides them without removing the second implementation.

## Consequences

An error in the evidence package affects containers and OS updates together. A host with a broken updater keeps its current image and needs manual repair.

This amends [ADR-008](008-platformctl.md). Host execution belongs to the agent. Under [ADR-019](019-cictl.md), `platformctl` owns operator tasks and `cictl` owns delivery logic. Update rules in [ADR-011](011-kairos-updates.md) remain in force.

## Retired: Podman hosts

No host runs Podman without Kubernetes anymore. `platform` therefore [removes](https://github.com/sphr2k/platform/issues/210) the Quadlet provider, the Podman image resolver and the commands `platform-agent imageguard`.

On such a host the OpenTofu provider was the writer of the policy file, a second adapter resolved images from Podman's storage, and Podman loaded the hook from `hooks.d`, which also covered containers started by hand.

ImageGuard now runs only on k3s nodes. The policy types stay independent of Kubernetes, because platformctl compiles the first policy of a node before the cluster can.
