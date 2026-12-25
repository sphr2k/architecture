# Podman host at Oracle

`podman-host` is one VM for the containers of cloud services. The stack `podman-host` in the private cloud repository owns the VM, its network, its public address and the bastion. The [host image](../../../platform/kairos/README.md#podman-host) and the [Quadlet provider](../../../specs/quadlet-provider.md) have their own documents.

The host currently runs no service and is stopped.

## Add a service

Each service has its own stack for its containers. The infrastructure stack stays untouched. AIOStreams was the first service and has moved to the homelab cluster. Copy the pattern from its [last version](https://github.com/sphr2k/cloud/tree/aaed3e5b1396d05677c9dc60191c7c41d538e6b8/stacks/aiostreams-containers):

| File | Purpose |
| --- | --- |
| `setup.py` | Passes the secrets to OpenTofu. For an apply it also opens the tunnel through the bastion. |
| `tofu.tfrc`, `stack.json` | Load the Quadlet provider from GHCR. |
| `tofu/main.tf` | ImageGuard policy, secrets, network and Quadlets. |

1. Give the stack Oracle access in the Forge policy.
2. Create its Doppler config with the secrets of the service and `HOST_SSH_KEY`. A stack reads only its own config, so copy the key from the config of `podman-host`.
3. Set the current bastion ID in `setup.py`. It is the output `bastion_id` of the stack `podman-host`.
4. Start the VM before merging. An apply cannot reach a stopped host.

Two things exist only once per host: the ImageGuard policy, and ports 80 and 443. Two stacks must not both manage them. Decide who owns them before adding a second service.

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
