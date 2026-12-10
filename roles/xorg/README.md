# xorg

Installs the Fedora Xorg X11 server and configures the X11 session startup.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `xorg:packages`, `xorg:install` | Installs the Xorg server, input driver and X11 utilities. |
| `configure.yml` | `xorg:configure` | Deploys `~/.xinitrc`. |
| `validation.yml` | `xorg:validation` | Verifies packages, `/usr/bin/X` and `.xinitrc`. |

## Variables

`defaults/main.yml`:

- `xorg_package_sets` - Xorg server, input driver and X11 utilities.

Account paths and ownership come from the shared workstation facts.

## Templates

- `templates/xinitrc.j2` renders the executable `~/.xinitrc`.
