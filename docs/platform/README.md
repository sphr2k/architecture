# Platform tools and images

[Platform](https://github.com/sphr2k/platform) builds and publishes tools, images and an OpenTofu provider through the shared [product workflow](../ci/architecture.md#products). `product.toml` lists the Go products. Run component commands from the corresponding source directory.

| Component | Guide |
| --- | --- |
| platformctl | [Operator reference](platformctl/README.md) · [Local GitOps](../homelab/README.md) · [Specification](../specs/platformctl.md) |
| platform-operator and platform-agent | [Specification](../specs/platform-operator.md) |
| Forge | [Source and release boundaries](forge/README.md) · [Configuration](forge/config/forge/README.md) · [Cloudflare](forge/config/forge/cloudflare.md) |
| Cloudflare provider | [Overlay, check and upstream update](https://github.com/sphr2k/platform/blob/main/projects/cloudflare-provider/README.md) · [Use in a stack](../cloud/delivery/README.md) |

Use hosted CI or [Run Cloud](../../agents/shared/run-cloud.md) for Go builds and tests. Verify the pinned version and artifact identity before adoption.
