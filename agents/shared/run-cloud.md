# Run Cloud sandboxes

Run Cloud provides disposable Linux VMs (AMD64, root) for Go builds and tests from the workstation. Use one sandbox per task, reuse it while you iterate and remove it at the end.

The API key is in the workstation keyring. Set it in every shell call that uses the CLI. "Not logged in" means that the variable is missing. `runcloud login` is not needed.

```sh
export RUN_CLOUD_API_KEY="$(keyring get runcloud api)"
```

## Build and test

1. Create the sandbox and keep its ID. The full `platform` build needs this size. With 8 GiB the compiler is killed.

   ```sh
   npx -y runcloud@latest sandbox create --name <repo>-<task> --cpu 8 --memory 16384 --disk 40 --timeout 3600 --no-secrets --json | jq -r .id
   ```

   `--timeout` is the lifetime of the sandbox in seconds. The default is only 300.

2. From the repository root, upload the working tree, including uncommitted files. Replace `<tmp>` with your scratch directory.

   ```sh
   git ls-files -co --exclude-standard -z | tar --null --no-xattrs -T - -czf <tmp>/src.tgz
   npx -y runcloud@latest sandbox cp <id> <tmp>/src.tgz :/root/src.tgz
   ```

3. Install the tools. The image has neither Go nor Git, and some tests need Git. Take the Go version from `go.mod`.

   ```sh
   npx -y runcloud@latest sandbox exec <id> --timeout 600 'set -e; cd /root; mkdir -p src gotmp; tar xzf src.tgz -C src
   apt-get update -qq; apt-get install -y -qq git >/dev/null
   curl -fsSL https://go.dev/dl/go<version>.linux-amd64.tar.gz | tar xz -C /usr/local'
   ```

4. Build and test. `exec` returns the exit code of the command. Piping `go test` into `tail` or `grep` hides a failure.

   ```sh
   npx -y runcloud@latest sandbox exec <id> --timeout 1800 'cd /root/src/projects/platform && export PATH=/usr/local/go/bin:$PATH GOTMPDIR=/root/gotmp && go build ./... && go test ./...'
   ```

   The first full run of `platform` takes about six minutes. Run it in the background. Later runs reuse the Go cache in the sandbox.

5. After an edit, copy the changed file with `sandbox cp <id> <file> :/root/src/<file>` and repeat step 4. After deleting or renaming files, remove `/root/src` in the sandbox, then upload and unpack the tree again.

6. Remove the sandbox, also after a failure: `npx -y runcloud@latest sandbox rm <id>`.

## Behavior to know

- Every `exec` starts a new shell in `/`. Repeat `cd` and `export` in each call.
- `/tmp` is held in memory. `GOTMPDIR` keeps Go's temporary files on the disk.
- A sandbox pauses after five idle minutes. The connection can also drop when its host restarts. If `exec` reports `sandbox is paused, not running`, run `sandbox resume <id>` and repeat the command. Files on the disk are kept.
- `signal: killed` or `out of memory` means the sandbox is too small. Create a larger one. For `platform`, `GOFLAGS=-p=1` was not enough to stay within 8 GiB.
