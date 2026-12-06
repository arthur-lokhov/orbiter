# display_manager

Installs and configures the Ly display manager on a dedicated virtual terminal.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `display_manager:packages`, `display_manager:install` | Installs Ly. |
| `configure.yml` | `display_manager:configure` | Sets the X server and Xinitrc options. |
| `service.yml` | `display_manager:service` | Disables competing VT services and starts Ly. |
| `validation.yml` | `display_manager:validation` | Verifies configuration and the active service. |

## Variables

`defaults/main.yml`:

- `display_manager_package_sets` - Ly packages.

`inventory/group_vars/all/display_manager.yml`:

- `display_manager_vt` - virtual terminal used by Ly (`tty1`).

## Notes

`service.yml` stops the Ly KMSCON and generic KMSCON services, removes stale target links, flushes handlers, stops Getty on the chosen VT and enables `ly@<vt>.service`. `Reload systemd` is the role handler.
