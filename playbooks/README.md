# Playbooks

The orchestration layer. Every playbook targets the `workstation` group, uses a local connection, runs one host at a time and stops on the first error.

All three playbooks share the same preflight structure:

- `tasks/preflight.yml` asserts the target distribution and major version.
- `tasks/workstation_facts.yml` resolves `workstation_uid`, `workstation_gid`, `workstation_home` and `workstation_group` once.
- Both are imported with the `always` tag so role tasks can rely on the facts without parsing `getent` themselves.
- The play-level `environment: "{{ proxy_env }}"` gives every task the proxy.

## Order

Run the playbooks in numeric order:

1. `01-reconfigure-workstation.yml`
2. `02-desktop-configuration.yml`
3. `03-optional-settings.yml`

```sh
ansible-playbook playbooks/01-reconfigure-workstation.yml
ansible-playbook playbooks/02-desktop-configuration.yml
ansible-playbook playbooks/03-optional-settings.yml
```

The Vault password is required because `inventory/group_vars/all/wifi.yml` and `roles/xray/files/config.json` are encrypted, and the `remote_access` SSH material must be encrypted before it is committed. Pass `--ask-vault-pass` or use a configured Vault password source.

## 01 - Reconfigure workstation

Base system and networking.

| Role | Purpose |
| --- | --- |
| `xray` | Local proxy service used by all installation tasks. |
| `dnf` | DNF5, repositories, RPM Fusion and automatic updates. |
| `etckeeper` | Git history for `/etc`. |
| `network_stack` | Netplan with NetworkManager, VPN plugins, Wi-Fi and kernel tunables. |
| `opendoas` | Privilege escalation and the `sudo` shim. |
| `filesystem` | ZRAM and periodic trim. |
| `hostname` | Hostname and `/etc/hosts`. |
| `shell` | Zsh, plugins, prompt, aliases and the mise toolchain. |

## 02 - Desktop configuration

X11, NVIDIA and the desktop.

| Role | Purpose |
| --- | --- |
| `xorg` | Xorg X11 server and `~/.xinitrc`. |
| `display_manager` | Ly on the configured virtual terminal. |
| `nvidia` | NVIDIA driver, DKMS module and module options. |
| `desktop_environment` | i3, fonts, user configuration and session units. |
| `desktop_theme` | GTK, Kvantum, icon and cursor themes. |

`nvidia` detects hardware first and skips the rest when no GPU is present.

## 03 - Optional settings

Opt-in roles controlled by `inventory/group_vars/all/features.yml`.

| Role | Toggle | Purpose |
| --- | --- | --- |
| `gamerun` | `gamerun_enabled` | Steam, GameMode and GE-Proton. |
| `media` | `media_enabled` | RPM Fusion FFmpeg and multimedia apps. |
| `containers` | `containers_enabled` | Rootless Podman and image pruning. |
| `remote_access` | `remote_access_enabled` | SSH client material and the Remmina RDP/VNC client. |
| `observability` | `observability_enabled` | Loopback-only VictoriaMetrics, VictoriaLogs, Grafana and exporters. |

## Tags

Role entries use the bare role name, for example `--tags nvidia`. Task files use `<role>:<task>`, for example `--tags nvidia:build`.

```sh
# Run only the NVIDIA role.
ansible-playbook playbooks/02-desktop-configuration.yml --tags nvidia

# Rebuild the NVIDIA kernel module only.
ansible-playbook playbooks/02-desktop-configuration.yml --tags nvidia:build

# Show every available tag.
ansible-playbook playbooks/01-reconfigure-workstation.yml --list-tags
```

The `always` tag is reserved for preflight, workstation fact resolution and the read-only `nvidia:detect` import (needed by every other NVIDIA tag).

## Checks

```sh
# Parse the playbooks and role imports.
ansible-playbook playbooks/01-reconfigure-workstation.yml --syntax-check
ansible-playbook playbooks/02-desktop-configuration.yml --syntax-check
ansible-playbook playbooks/03-optional-settings.yml --syntax-check
```

See the top-level `README.md` for role authoring rules and the canonical package template.
