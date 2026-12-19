> Quelle: [`homelab-oke/docs/adr/0007-logical-ci-caches.md`](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/docs/adr/0007-logical-ci-caches.md). Status und Inhalt beziehen sich auf diese Revision.

# Logical CI caches and execution placement

Status: accepted (2026-11-14). Rollout is tracked in [#533](https://github.com/sphr2k/homelab/issues/533).

## Context

A Renovate Task required amd64 while its cache PVCs required the arm64 local
worker. No amount of free capacity could satisfy both constraints. Cache data
is disposable acceleration; it must not decide which architecture can run a job.
Local PV node affinity correctly describes real storage and must remain intact.

## Decision

Operator-owned execution profiles declare an execution class and logical cache
keys. Capacity policy maps keys to namespace-local PVC backends per profile.
At Pod creation, an optional admission hook in the existing capacity controller
chooses a compatible cache backend using its current queue/resource observation.
TaskRun identity, native inline Tasks, parameters, results and Chains evidence
remain unchanged. No replacement Pod or second execution authority is introduced.

Tasks initially declare emptyDir volumes and operator-owned logical cache metadata.
For immediately available capacity the hook can substitute compatible warm PVCs.
Missing, unbound or incompatible cache backends stay cold. If execution must wait,
the Pod retains portable cold caches. The hook never reserves capacity or performs
API writes/provisioning; it uses a private copy of the real admission algorithm.
Concurrent Pod creations may observe the same free capacity. The hook is a cache
placement hint, not an admission reservation; the gate still serializes dispatch.
Pods requesting fsGroup retain cold caches to avoid recursive ownership changes
to shared cache data.
The existing scheduling gate remains authoritative after all defaults/webhooks.
The optional cache hook fails open to the original cold specification when
unavailable; this must not weaken the independent scheduling gate.

Ready compatible Spot capacity precedes local fallback. Maintenance may fall back
to Node 1; ordinary builds may fall back to compatible Node 3, not Node 1.
The driver's initial selection is explicitly control work. Final publication
retains its existing identity/serialization and explicit local placement boundary;
it is not ordinary build capacity. The registry owns concrete class membership,
backend mapping and ordering. New Spot provisioning retains the existing
startup, local-wait, resource and useful-work forecast. Spot prices remain
observations; this change does not introduce monetary optimization.

## Alternatives and consequences

Removing affinity from local PVs would misrepresent where data exists. hostPath
mounts would bypass the existing worker storage boundary. Mutating a pending
TaskRun or an already-created Pod cannot implement this: TaskRun spec and Pod
volumes are immutable. A new CSI storage system is unnecessary for disposable
caches. Native task resolution is too early for PipelineRuns: Tekton resolves their
remote Tasks before the individual TaskRuns exist, including work behind DAG
barriers. Reserving capacity at that point would reserve future work. A live
PipelineRun probe exposed this limitation; the direct TaskRun resolver prototype
was discarded. Pod CREATE admission supplies the required hook instead.

Cold execution can cost more download time but remains schedulable independently
of cache location. Warm volume selection becomes immutable for that Pod: loss of its
selected capacity after Pod creation does not permit changing its Pod volumes.
The selected storage/capacity must recover through normal admission/provisioning, or the
run must be retried. This design does not provide live failover after binding.

The hook uses the controller's existing read permissions and does not need
TaskRun/ResolutionRequest write grants or new Secret API access. The namespace's reviewed workload creation authority
remains trusted; cache metadata is not an untrusted-tenant boundary.
Migration must update the runner, Tasks and capacity policy together; old runner
images cannot consume these new Task/profile contracts. Unlabeled work retains
the previous eligibility during handoff so already-running orchestration drivers
can finish submitting their old Tasks. New driver settings always assign an
explicit class, including their initial selection and final publication.

## Local validation on 2026-11-14

With Argo paused for the capacity application and the cluster writer stopped,
the local controller held the existing Lease. An isolated native PipelineRun
passed through a probe-only CREATE webhook to the local process: its amd64
worker used the compatible Node 1 warm backend and completed successfully.
A second native pipeline received cold caches while a slot was occupied, stayed
gated, and succeeded after release. With the test hook service unavailable and
failurePolicy Ignore, a further pipeline retained cold caches and waited behind
a real render job before succeeding. No Spot claim was created for these probes.
Non-root cold caches also worked without fsGroup. PV definitions and cache file
permissions were not changed by the probes. This is local integration evidence,
not verification of a published runner/controller release or a deployed GitOps
rollout. The isolated hook and relay were removed after the experiment.
