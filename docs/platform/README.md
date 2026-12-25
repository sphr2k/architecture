# Platform tools and images

[Platform](https://github.com/sphr2k/platform) builds and publishes tools and images through the shared [product workflow](../ci/architecture.md#products). `product.toml` lists the Go products. Run component commands from the corresponding source directory.

| Component | Guide |
| --- | --- |
| platformctl | [Operator reference](platformctl/README.md) · [Local GitOps](../homelab/README.md) · [Future interface](../specs/platformctl.md) |
| Kairos | [Images, installation media and acceptance](kairos/README.md) |
| Forge | [Source and release boundaries](forge/README.md) · [Configuration](forge/config/forge/README.md) · [Cloudflare](forge/config/forge/cloudflare.md) |

Use hosted CI or [Run Cloud](../../agents/shared/run-cloud.md) for Go builds and tests. Verify the pinned version and artifact identity before adoption.
