# .devcontainer Directory

Guidance for coding agents working on the development container configuration.
This file is intentionally generic so any repository can copy it as-is.

## Files

- [`devcontainer.json`](devcontainer.json): container definition, features, and lifecycle commands.
- [`Dockerfile`](Dockerfile): optional base image build (currently unused; `image` is set directly).
- [`apt-packages.txt`](apt-packages.txt): OS packages installed by `onCreateCommand`.
- [`requirements.txt`](requirements.txt): Python packages installed by `postCreateCommand`.
- [`requirements-ansible.txt`](requirements-ansible.txt): Python packages injected into the
  pipx-managed Ansible environment.
- [`.eget.toml`](.eget.toml): eget configuration (install target and upgrade behaviour).
- [`TROUBLESHOOTING.md`](TROUBLESHOOTING.md): known build failures and their fixes.

## Container setup

- Base image: `mcr.microsoft.com/devcontainers/base:jammy`.
- Features are declared in `devcontainer.json` under `features` (keep the list alphabetical).
- `containerEnv` sets `DEBIAN_FRONTEND=noninteractive` and points `EGET_CONFIG` at `.eget.toml`.
- `initializeCommand` runs on the host before the container starts; use it to pre-create
  directories required by bind mounts.
- `onCreateCommand` pre-creates `~/.local/bin`, then installs the OS packages listed in
  `apt-packages.txt`.
- `postCreateCommand` installs the Python requirements, bootstraps Ansible via `pipx`, injects
  `requirements-ansible.txt` into that environment, and installs the `pre-commit` hooks.
- CLI tools that are not available as features are installed with `eget` in
  `postCreateCommand`; pin versions and asset filters explicitly.

## Troubleshooting

See [`TROUBLESHOOTING.md`](TROUBLESHOOTING.md) for known build failures, including the
discontinued `devcontainers-contrib` feature namespace and the default Docker bridge subnet
mismatch.

## Maintenance invariant

- Keep the feature list in `devcontainer.json` alphabetical.
- Prefer `devcontainers-extra` over the discontinued `devcontainers-contrib` namespace.
- Add OS packages to `apt-packages.txt` and Python packages to `requirements.txt` instead of
  inlining them in lifecycle commands.
- Update `TROUBLESHOOTING.md` after recurring devcontainer failures or meaningful
  troubleshooting wins.
