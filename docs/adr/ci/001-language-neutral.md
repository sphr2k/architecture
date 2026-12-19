> Quelle: [`ci/docs/adr/001-language-neutral.md`](https://github.com/sphr2k/ci/blob/89912254301e9875b71145feb9d4ff83e5a42a4b/docs/adr/001-language-neutral.md). Status und Inhalt beziehen sich auf diese Revision.

# ADR-001: Language-neutral CI

Accepted design. Name repository ci, not go-ci. Common evidence/promotion policy with language adapters; Go first, TypeScript later. GitHub-hosted Actions and ko initially instead of extending homelab-ci or using BuildKit for pure Go. Keep future adapters independent of Go and avoid building a custom runner. Tradeoff: GitHub coupling and explicit adapter contracts.
