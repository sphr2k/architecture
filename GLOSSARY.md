# Shared vocabulary

## Shared delivery

These terms distinguish build reuse, release qualification and deployment.

**Build fingerprint**: A key for finding potentially reusable build outputs.
_Avoid_: release ID

**Source commit**: The immutable source revision of a build or qualification. Reused components can have earlier build revisions.

**Artifact digest**: The content identity of an immutable artifact.
_Avoid_: tag

**Release record**: A qualified set of named **artifact digests** bound to a **source commit**.

**Reservation**: A GitHub draft release that binds a version to one **source commit** until the publication completes. A later run finishes it with the original **release record**.
_Avoid_: draft

**Release channel**: A moving discovery reference to a qualified release.
_Avoid_: deployment pin

**Stack**: An independently managed set of resources with its own state and lifecycle. A stack can exist without an application release.

**Common stack**: The **stack** for resources of one provider that several stacks or outside consumers use.
_Avoid_: global stack

**Inline Worker**: A Worker whose source lives in its **stack** because it needs no build step and has no dependencies.

**Product**: A repository, or a part of one, that releases versioned artifacts and never deploys them.

**Deployment repository**: A repository that owns desired state and rolls it out, such as `cloud` and `homelab`. It never builds artifacts.

**App Kit**: The shared library `app-kit` for applications, with a host-independent React entry and separate parts for backend, contract, frontend and tests.

**Common Shell**: The frame that all Worker applications share around their pages, such as top navigation, page layout and optional avatar. Each application describes itself to it in a semantic configuration.
_Avoid_: layout, template

**Update run**: The one Renovate run in `ci` that opens pull requests in every repository.
_Avoid_: autopilot

**Required check**: The check `ci / result` that a pull request has to pass before it can merge.

## Homelab

**Host** is a machine that is listed in the inventory.

**Node** is a **host** assigned to the **cluster**. Its name and control-plane or worker role exist before it joins.

**Cluster** is the Kubernetes environment formed by those **nodes**.

**Cluster bootstrap** establishes shared services up to the handoff to **GitOps**.

**App** is one component directory under `cluster/`. Argo CD runs it as one Application.

**GitOps** is the operating model in which the desired state published in Git governs managed cluster resources.
