# opendoas

Installs OpenDoas, deploys its rules and provides a `sudo` compatibility shim.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `opendoas:packages`, `opendoas:install` | Installs `opendoas`. |
| `configure.yml` | `opendoas:configure` | Deploys and validates `/etc/doas.conf`. |
| `shim.yml` | `opendoas:shim` | Installs and syntax-checks the doas-sudo shim. |
| `validation.yml` | `opendoas:validation` | Verifies packages, rules and the shim. |

## Variables

`defaults/main.yml`:

- `opendoas_package_sets` - OpenDoas packages.
- `opendoas_sudo_shim_version` - pinned doas-sudo-shim version.
- `opendoas_sudo_shim_path` - shim path (`/usr/local/bin/sudo`).
- `opendoas_sudo_shim_url` - shim download URL.

`inventory/group_vars/all/opendoas.yml`:

- `opendoas_config` - list of rules with `permit`, optional `setenv` and `identity`.

## Templates

- `templates/doas.conf.j2` renders `/etc/doas.conf` with mode `0400`.
