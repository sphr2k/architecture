# ADR-009 — Scan deployed artifacts periodically

Status: accepted

A build-time scan misses new disclosures about unchanged artifacts. To keep Homelab CI short, a shared Grype CronJob should scan deployed versions daily outside build and release workflows.

CI retains tests, static analysis, SBOM, provenance and [identity verification](002-release-contract.md). Scans do not gate build, qualification, promotion or deployment. Operations reports relevant findings and coverage gaps by immutable digest and, for images, the deployed architecture. The operator decides on updates or rollback.

We accept the delay until the next scan and give up Go-specific reachability analysis. Coverage remains incomplete until rollout. Missing results never count as a pass.
