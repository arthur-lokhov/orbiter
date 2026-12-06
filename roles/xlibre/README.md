# xlibre

Installs the XLibre X11 server from its COPR repository and configures the X11 session startup.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `preflight.yml` | `xlibre:preflight` | Installs `dnf5-plugins` for COPR support. |
| `repository.yml` | `xlibre:repository` | Enables the XLibre COPR repository. |
| `packages.yml` | `xlibre:packages`, `xlibre:install` | Installs the XLibre X11 stack. |
| `configure.yml` | `xlibre:configure` | Deploys `~/.xinitrc`. |
| `validation.yml` | `xlibre:validation` | Verifies packages, repository and `.xinitrc`. |

## Variables

`defaults/main.yml`:

- `xlibre_package_sets` - XLibre server, input driver and X11 utilities.
- `xlibre_bootstrap_packages` - `dnf5-plugins`.
- `xlibre_copr_repository` - COPR project name.
- `xlibre_copr_repo_file` - expected generated repository file.

Account paths and ownership come from the shared workstation facts.

## Templates

- `templates/xinitrc.j2` renders the executable `~/.xinitrc`.
