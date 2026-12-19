> Quelle: [`incus-ops/docs/adr/014-public-repository.md`](https://github.com/sphr2k/incus-ops/blob/f2d996cfbecde2e5ee61f9e63142854fa4acbca1/docs/adr/014-public-repository.md). Status und Inhalt beziehen sich auf diese Revision.

# ADR-014 – Public repository

The owner accepted the public repository and selected Apache-2.0.

Keep actual homelab manifests, private endpoints, bootstrap credentials and operational backups separate from the public source repository. Use synthetic examples and test fixtures.

The [project license](https://github.com/sphr2k/incus-ops/blob/f2d996cfbecde2e5ee61f9e63142854fa4acbca1/LICENSE) applies to incus-ops. Dependencies retain their upstream licenses. The [distribution notes](https://github.com/sphr2k/incus-ops/blob/f2d996cfbecde2e5ee61f9e63142854fa4acbca1/docs/third-party-notices.md) describe their license texts and pinned source references.
