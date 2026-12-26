# Podman host at Oracle

`podman-host` is one VM for the containers of cloud services. The stack `podman-host` in the private cloud repository owns the VM, its network, its public address and the bastion. Before the next start, its host image [moves to openSUSE Leap](../../../specs/kairos-exit.md#podman-host). The [Quadlet provider](../../../specs/quadlet-provider.md) has its own document.

The host is currently not deployed. `enabled = false` in the stack removed it from Oracle and kept the code. Set it to `true` to create a new VM with a new public address and a new bastion.

## Add a service

Each service has its own stack for its containers. The infrastructure stack stays untouched. AIOStreams was the first service and has moved to the homelab cluster. Copy the pattern from its [last version](https://github.com/sphr2k/cloud/tree/aaed3e5b1396d05677c9dc60191c7c41d538e6b8/stacks/aiostreams-containers):

| File | Purpose |
| --- | --- |
| `tofu.tfrc`, `stack.json` | Load the Quadlet provider from GHCR. `setup` in `stack.json` [names the secrets](../../../ci/stack-cd.md#credentials-and-preparation). |
| `tofu/main.tf` | ImageGuard policy, secrets, network and Quadlets. |

1. Give the stack Oracle access in the Forge policy.
2. Create its Doppler config with the secrets of the service and `HOST_SSH_KEY`. A stack reads only its own config, so copy the key from the config of `podman-host`.
3. Open the tunnel through the bastion for an apply. In the last version `setup.py` did this, but CI runs no such hooks any more. This has to be solved before the first service returns. The bastion ID is the output `bastion_id` of the stack `podman-host`.
4. Deploy and start the VM before merging. An apply cannot reach a missing or stopped host.

Two things exist only once per host: the ImageGuard policy, and ports 80 and 443 with Caddy. Two stacks must not both manage them. Before adding a second service, move them to a shared stack. Services then join Caddy's network.

### Idea: routing by labels

Not built or tested. With [caddy-docker-proxy](https://github.com/lucaslorentz/caddy-docker-proxy), a service could bring its route as labels in its Quadlet, instead of a change to the shared Caddyfile:

```ini
[Container]
Network=caddy
Label=caddy=app.example.com
Label="caddy.reverse_proxy={{upstreams 3000}}"
```

- **No socket for Caddy.** The Podman socket gives root on the host, and Caddy faces the internet. Mounting it with `:ro` does not help. A small proxy such as [wollomatic/socket-proxy](https://github.com/wollomatic/socket-proxy) holds the socket and allows only `GET` on the paths the plugin needs. Caddy reaches it through `DOCKER_HOST` in an internal network of their own.
- **Reading can expose secrets.** Inspecting a container can show its environment variables. Allow that path only if the plugin needs it.
- **Podman.** The plugin targets Docker. Its option `CADDY_DOCKER_NO_SCOPE=true` is meant for Podman.

The ImageGuard policy stays central, so each new image still needs a change there. For a few services, a fixed Caddyfile is simpler.

## Open a shell through the bastion

SSH on the host accepts connections only from the bastion. Use this for diagnosis. Changes to containers belong in the stack.

You need the `oci` CLI with a login that may use the bastion, and `HOST_SSH_KEY` from the Doppler config of `podman-host`. Save the key as `host` with mode 0600 in an empty private directory and run the commands there.

```sh
ssh-keygen -q -t rsa -b 3072 -N "" -f bastion
SESSION=$(oci bastion session create-port-forwarding --bastion-id "$BASTION_ID" \
  --key-type PUB --ssh-public-key-file bastion.pub \
  --target-private-ip "$HOST_IP" --target-port 22 --session-ttl 1800 \
  --query data.id --raw-output)
ssh -i host -o IdentitiesOnly=yes \
  -o ProxyCommand="ssh -i bastion -o IdentitiesOnly=yes -W %h:%p $SESSION@host.bastion.$REGION.oci.oraclecloud.com" \
  "root@$HOST_IP"
```

`HOST_IP` is the private address of the VM. For the first seconds, a new session answers `Permission denied (publickey)`. Wait and repeat the last command. The session ends after 30 minutes. Delete the directory afterwards.

## Start and stop

```sh
oci compute instance action --instance-id "$INSTANCE_ID" --action START
oci compute instance action --instance-id "$INSTANCE_ID" --action SOFTSTOP
```

The host keeps its public address while it is stopped. After a start, its containers start by themselves.

If a service has moved elsewhere but its containers are still on the host, starting it runs the service twice. Remove the default route of the VM's network first, remove the containers through the stack, then restore the route. The bastion works without that route.
