# gamerun

Installs Steam and gaming tools, adds the workstation user to the GameMode group and installs GE-Proton for Steam.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `preflight.yml` | `gamerun:preflight` | Verifies multilib package availability. |
| `packages.yml` | `gamerun:packages`, `gamerun:install` | Installs Steam, GameMode, MangoHud and multilib packages. |
| `configure.yml` | `gamerun:configure` | Adds the user to the GameMode group. |
| `proton_ge.yml` | `gamerun:proton_ge` | Downloads, verifies and installs the latest GE-Proton. |
| `validation.yml` | `gamerun:validation` | Verifies packages, group membership and GE-Proton. |

## Variables

`inventory/group_vars/all/features.yml`:

- `gamerun_enabled` - run this role in playbook 03.

`defaults/main.yml`:

- `gamerun_package_sets` - Steam, GameMode, MangoHud and multilib packages.
- `gamerun_gamemode_group` - GameMode group name.
- `gamerun_multilib_package` - package used to verify multilib.
- `gamerun_ge_release_url` - GitHub latest-release endpoint.

## Notes

GE-Proton is skipped until Steam has completed its first launch and created `~/.steam/steam` plus `~/.local/share/Steam`. Downloads, checksum verification and extraction happen in a `tempfile` directory under `/tmp`, which is always removed. The role does not overwrite an incomplete existing GE-Proton install.
