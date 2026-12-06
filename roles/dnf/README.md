# dnf

Configures DNF5, repository overrides, RPM Fusion and automatic updates.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `dnf:packages`, `dnf:install` | Installs the canonical `dnf_package_sets`. |
| `configure.yml` | `dnf:configure` | Writes global options to `/etc/dnf/dnf.conf`. |
| `repositories.yml` | `dnf:repositories` | Manages local mirrors and the Cisco OpenH264 override. |
| `rpmfusion.yml` | `dnf:rpmfusion` | Imports RPM Fusion keys and release packages. |
| `automatic.yml` | `dnf:automatic` | Configures `automatic.conf` and the automatic timer. |
| `validation.yml` | `dnf:validation` | Verifies packages, overrides, RPM Fusion and the timer. |

## Variables

`defaults/main.yml`:

- `dnf_package_sets` - DNF5 management packages.
- `dnf_options` - global `/etc/dnf/dnf.conf` options.
- `dnf_automatic_options` - `automatic.conf` policy values.

`inventory/group_vars/all/dnf.yml`:

- `dnf_rpmfusion_enabled` - install RPM Fusion.
- `dnf_cisco_openh264_disabled` - disable the Cisco OpenH264 repository.
- `dnf_automatic_enabled` - enable the automatic update timer.
- `dnf_repository_mirrors` - map of repository ID to ordered base URLs.

## Templates

- `templates/repository-mirrors.repo.j2` deploys `/etc/dnf/repos.override.d/80-orbiter-mirrors.repo`.

## Notes

- RPM Fusion installation asserts that the proxy is enabled and verifies proxy connectivity before downloading release packages.
- `Refresh DNF metadata` runs after repository changes.
- Temporary RPM Fusion downloads use `tempfile` and are removed in `always`.
