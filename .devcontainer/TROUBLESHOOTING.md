# .devcontainer Troubleshooting

Known failure modes for the development container build and how to resolve them.

## Feature fails to install during build

Two independent causes have been observed; check both.

### 1. Discontinued feature namespace

The `devcontainers-contrib` org was replaced by `devcontainers-extra`. Features under
`ghcr.io/devcontainers-contrib/...` are discontinued and fail to install, typically with
`HTTP Error 401: Unauthorized` followed by `HTTP Error 403: Forbidden` from the OCI registry.
Use the `devcontainers-extra` equivalent, for example:

```jsonc
"ghcr.io/devcontainers-extra/features/actionlint:1": {}
```

The canonical fix lives in the org `.github` repo.

### 2. Broken default Docker bridge

If the build cannot reach the network, the container's default gateway may be unreachable.
Confirm the default bridge network subnet matches the `docker0` interface:

```bash
docker network inspect bridge --format '{{json .IPAM.Config}}'   # e.g. 172.17.0.0/16
ip -4 -br addr show docker0                                      # must show the same gateway
```

If `docker0` has drifted to a different subnet (for example `172.18.0.1/16` while the network
expects `172.17.0.1`), containers on the default bridge get an unreachable gateway and every
build-time download fails. Fix it in place without restarting the daemon or other containers:

```bash
sudo ip addr add 172.17.0.1/16 dev docker0
sudo ip link set docker0 up
```

If the gateway is reachable but outbound traffic is still dropped, check the NAT/masquerade
rule for the bridge subnet; the mechanism depends on the firewall stack in use.

Verify with `docker run --rm alpine ping -c1 8.8.8.8`. This in-place fix does not survive a
daemon restart; on restart `docker0` is recreated from `bip` in `/etc/docker/daemon.json`, so
keep that setting correct for a persistent fix.

Custom bridge networks and `host` networking are unaffected, which is why only the
default-bridge build fails.

## pip fails with ENOTDIR on ~/.local/bin/uv

`eget` creates its `target` path as a FILE when the path does not exist, so every installed
tool overwrites the same file and `pip` then fails with `ENOTDIR` on `~/.local/bin/uv`.
`onCreateCommand` pre-creates `~/.local/bin` with `mkdir -p` to prevent this. If you change the
install target in `.eget.toml`, pre-create the new directory in `onCreateCommand` too.

## Ansible conflicts between apt and pipx

Install Ansible through `pipx` (as `postCreateCommand` does) rather than `apt`: the `python`
and `pipx-package` features manage their own environments, and an apt-installed Ansible can
shadow or conflict with them. Inject extra Python dependencies into the pipx environment with
`pipx inject ansible -r .devcontainer/requirements-ansible.txt`.

## apt-get hangs on an interactive prompt

`containerEnv` sets `DEBIAN_FRONTEND=noninteractive`. If you add package installation outside
`onCreateCommand`, set the variable the same way, or the build can hang on an interactive
prompt (for example `tzdata`).
