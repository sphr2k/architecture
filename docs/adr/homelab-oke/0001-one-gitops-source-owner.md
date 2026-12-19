> Quelle: [`homelab-oke/docs/adr/0001-one-gitops-source-owner.md`](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/docs/adr/0001-one-gitops-source-owner.md). Status und Inhalt beziehen sich auf diese Revision.

# ADR-0001 — One editable Kubernetes source, generated GitOps output

- **Status:** Accepted (existing architecture, documented 2026-11-02)
- **Decision owner:** Homelab platform
- **Scope:** Kubernetes deployment source and reconciliation, not GBN/iGB app releases
- **Evidence:** [platform source](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/platform.yaml),
  [Kluctl target](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/.kluctl.yaml),
  [deployment graph](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/deployment.yaml),
  [operations](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/docs/agents/operations.md)

## Context

The operator needs reviewable, reproducible Kubernetes desired state while
keeping Argo CD responsible for ongoing reconciliation. Separately editing
the rendered GitOps repository, manually applying local renders, or adding
new component-specific render pipelines would create competing writers.

## Decision

**`sphr2k/homelab` owns all editable cluster desired state.**
`homelabctl` plans/renders its Kluctl sources and publishes reviewed
render output to `sphr2k/homelab-gitops`; Argo CD consumes that output.
The generated repository must not be edited as deployment source.
HPC owns implementation/CRDs and publishes reviewed reusable artifacts,
not a second GitOps writer.

## Consequences

- Repositories have different responsibilities: source changes, immutable
  artifact publication, render publication and cluster reconciliation each
  require separate evidence.
- A successful PR/CI build, a successful render or a source revert is not
  by itself an observed cluster change/rollback.
- Recovery follows the source-owning workflow and Argo reconciliation.
  Avoid direct live patches that Argo immediately overwrites.
- This is a record of a **previously implemented** decision, not a new
  migration instruction. Do not add a second source, version/asset
  inventory or duplicate config in documentation.

## Alternatives not selected

Direct edits to generated GitOps, manual Kluctl production applies and
one render publisher per implementation repository would increase
configuration drift and ambiguous ownership.
