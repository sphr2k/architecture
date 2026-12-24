# Cloudflare provider overlay

This follows the [HPC Buildkite controller pattern](https://github.com/sphr2k/homelab-platform-components/tree/main/internal/buildkitecontroller).
The Go builder checks out the commit in `upstream.lock`, applies AST edits with
`dave/dst`, and installs the additions from `extensions/`. It fails if the
locked source or expected edit points do not match.

The overlay fixes two import problems tracked in [#39](https://github.com/sphr2k/mcp-gateway/issues/39).
It decodes portal-only tool and prompt overrides and initializes the existing
Access service token's local rotation counter on import.

## Check and build

From the stack root, run the focused regression test and compile the two
affected packages against the locked source.

```sh
go -C tofu/provider-overlay run . -check
```

Build the complete provider into a separate directory for local OpenTofu runs.

```sh
go -C tofu/provider-overlay run . \
  -output "$HOME/.local/lib/mcp-gateway/cloudflare-overlay/terraform-provider-cloudflare"
```

Pass `-source /absolute/path/to/cloudflare-git-mirror` to reuse a local mirror.
The builder still fetches and verifies the locked commit.

Use this block in a separate OpenTofu CLI configuration file. Use the absolute
path to the directory passed to the build command.

```hcl
provider_installation {
  dev_overrides {
    "registry.opentofu.org/cloudflare/cloudflare" = "/absolute/path/to/cloudflare-overlay"
  }
  direct {}
}
```

Run `plan` and `apply` with that file selected via `TF_CLI_CONFIG_FILE`. The usual
provider source and lock file still govern `tofu init`. The override applies only
to invocations that select the separate file. CI keeps using the published provider.
