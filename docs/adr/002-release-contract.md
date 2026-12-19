# ADR-002 — One OCI release contract and single-boundary verification

Status: active status quo for continuous releases; shared multi-component packager extraction tracked in [ci#98](https://github.com/sphr2k/ci/issues/98) and [ci#149](https://github.com/sphr2k/ci/issues/149).

## Context and decision
Continuous services need no artificial version bump; distributed products need stable versioned releases. `sphr2k/ci` owns one digest-bound OCI release contract supporting both profiles without duplicating schemas or verifiers.

Five identities stay distinct:
- **Build fingerprint:** a cache key for build reuse, never a release identity.
- **Source commit:** the immutable Git revision built or qualified.
- **Artifact digest:** the immutable OCI content and deployment identity.
- **Release record:** a signed inventory binding named component digests to one qualified source commit.
- **Release channel:** a moving discovery alias (`main` or SemVer series), never deployed directly.

Each component entry preserves the provenance, SPDX 2.3 SBOM and vulnerability assessment of the run that originally built those bytes. A release that reuses an unchanged component from the previous qualified release verifies its reuse lineage and never claims to have rebuilt it. Promotion never rebuilds.

### Verify once per trust boundary
Verification is expensive when repeated across stages and components. Pipeline stages enforce trust once at each boundary rather than re-verifying every component's four attestations at every handoff ([#112](https://github.com/sphr2k/infra/issues/112), [ci#147](https://github.com/sphr2k/ci/issues/147)):
1. **`build` (`build-oci-packages.yml`):** builds changed components, restores verified unchanged components when enabled, scans or records policy-skipped assessments, and publishes component manifests plus provenance, test, SPDX and vulnerability attestations in one parallel wave (thread pools sized up to the 32-component policy ceiling, [ci#143](https://github.com/sphr2k/ci/issues/143)).
2. **`qualify` (`qualify-continuous.yml`):** verifies every component's build/SBOM/vulnerability attestations and blob digests once, signs per-component qualification attestations (`oci-inventory`, `oci-previous-release`), and stages and signs the release record in the same pass under a single pinned trusted root (with retry on transient TUF root fetches, [ci#145](https://github.com/sphr2k/ci/issues/145)).
3. **`promote` (`release-continuous.yml`):** verifies the staged release record's own qualification attestation against the caller policy, confirms forward `main` ancestry against the currently promoted record, and advances `sha-<commit>` and `main` without re-verifying individual components.
4. **`infra` `plan` (`delivery/`):** verifies the pinned release record's qualification attestation against the stack's `release-policy.json` and `main` ancestry. `apply` consumes the verified digests embedded in the encrypted `tfplan`, and the delivery writer verifies manifest and layer SHA-256 digests when fetching bytes from GHCR. Standalone `continuous.py verify` retains deep per-component verification for explicit audits.

## Publication and recovery
Continuous records are authenticated by GitHub OIDC keyless attestations stored in GHCR via `@actions/attest` and ORAS referrers (no standalone Cosign signature). Historical SemVer records remain verifiable under their existing trust policy.

GHCR lacks compare-and-swap across Git and tags, so freshness is enforced by a serialized release writer, `main`-ancestry checks before and during promotion, immutable `sha-<commit>` readback, and consumer ancestry verification on `plan`. Equal identity is a no-op; divergent history or a same-commit digest conflict fails closed. Explicit rollback reverts `release-pin.json` in `infra` without moving the GHCR channel backwards.

## Alternatives and consequences
Mandatory SemVer creates churn for continuous services; deploying mutable tags is not reproducible; repeating full per-component attestation verification across `qualify`, `promote`, `plan` and `apply` multiplied GHCR/Sigstore latency and transient failure surface without adding trust beyond the pinned qualifier's record signature.
