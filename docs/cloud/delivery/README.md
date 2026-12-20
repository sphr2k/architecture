# Shared delivery core

Reusable multi-stack delivery modules under `delivery/`:

- `credentials.py`: exchanges the job's GitHub OIDC token at Forge for short-lived R2 state, Cloudflare API and Doppler credentials. Forge decides what a job may hold; stacks ask for read scopes on pull requests and write scopes on `main`.
- `verify_pin.py`: parses `release-pin.json`, derives `*-release` OCI image names, and verifies a release record's qualification attestation, policy and `main` ancestry.
- `stack_setup.py`: shared GitHub Actions setup helpers for masked `GITHUB_ENV` exports, provider-overlay verification/staging, Doppler secret loading, and Forge R2/Cloudflare credential exports.
- `cloudflare_worker.py`: verifies Worker OCI `Build Output v0` artifacts, uploads versions, promotes 100% deployments, and checks Worker health (`internal`, `oauth`, `signed`, `access-service-token`).
- `autopilot.py`: discovers `stacks/*/stack.json`, resolves the newest qualified `:main` release digest on GHCR, commits matching pins to `main` and dispatches the stack workflow, or opens/updates a PR when components differ from `portalConfig`.
