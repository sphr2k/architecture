# Automated Homelab dependency updates

Agreed M5 target. Keep the cluster current through small, independently deployable GitOps changes. [Periodic vulnerability assessment](../adr/009-periodic-scanning.md) is a separate M5 check for remaining exposure after updates. Flag blocked fixes and coverage gaps outside the promotion path. Neither a scan nor a deployment inventory is required to start an update.

## Ownership and eligibility

- The consumer owns the schedule, allowed sources, version ranges, minimum release age, groups and notification destination. Run Renovate daily and allow manual retry. Reuse shared CI discovery and guarded merge logic. Keep cluster credentials with the deployment runner.
- Start with explicitly allowed chart patches and image digest refreshes. Allow minor updates only for components with an explicit compatibility policy. Major versions, migrations, changes to trust or permissions and unknown changes require review. Keep Cilium, Envoy Gateway and OpenEBS in separate groups. Keep each chart and its matching CRDs together. [Kairos and k3s](homelab-updates.md) retain their own update path.
- Keep Group Buy Next and its operator independent. They provide a reference for guarded merging. Cloud delivery, automatic rebuilds and CVE-specific remediation are separate work.

## One promotion at a time

1. Discover candidates and group related pins. Multiple PRs may be open. Serialize promotion per cluster from the first merge through health confirmation, including across scheduled runs.
2. Render and validate the proposed source against the current base. Review the generated diff by policy. Reject unrelated changes, unexpected deletions and changes outside approved inputs. Run untrusted PR validation without deployment or merge credentials.
3. A trusted job checks repository, author, base, allowed diff and successful checks for the exact head. Recheck both revisions immediately before merging. Revalidate on drift. Never let a PR modify its own merge policy.
4. Render the merged revision with platformctl and publish through the existing GitOps path. Only Argo CD applies manifests. Record the source commit, GitOps commit and affected applications. If the desired output is unchanged, record a no-op. If another writer supersedes the revision, reconcile the new state before proceeding.
5. Run the same shared read-only health check available to local operators. Release the next group only after success. Persist pending and failed promotions across retries. Resume from the last confirmed step without merging or publishing twice.

## Shared health check

Capture a baseline before promotion. Check the inventory-selected cluster and use a bounded convergence timeout. A previously healthy revision cannot satisfy a new promotion.

- Require Argo CD to report the intended GitOps revision, Synced and Healthy for affected applications.
- Require expected nodes Ready, workload replicas available and active workload pods ready. Exclude successful completed Jobs. Compare restart and CrashLoopBackOff signals against the baseline. Unrelated existing faults do not create new failures.
- Use one shared public HTTPS check with certificate validation and the expected authentication redirect. Check cross-node connectivity and DNS for networking changes. Prefer fresh existing monitoring signals when available.
- Return a machine-readable result with the observed revision and actionable reasons. Missing or stale required evidence is inconclusive and stops promotion. Do not follow login redirects or log credentials.

No component-specific test suite, synthetic PVCs, secret rotation, recovery drills or staging cluster are required. Generic health cannot prove application semantics.

## Exceptions and acceptance

Stop the queue on failure or timeout. Keep the failed revision visible, notify once per incident and allow explicit retry or a corrective GitOps change. Never blindly roll back CRDs or persistent state. Track the first eligible update time across rebases and report overdue or blocked groups against a configurable age limit. Successful updates remain silent.

Accept one routine eligible update from discovery through live convergence. Use fixtures to show that stale health, a moved PR head, an unsafe diff and failed convergence cannot promote the next group. No deliberate cluster outage.
