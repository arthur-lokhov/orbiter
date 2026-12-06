# hostname

Sets the system hostname and manages `/etc/hosts`.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `configure.yml` | `hostname:configure` | Sets the hostname and renders `/etc/hosts`. |
| `validation.yml` | `hostname:validation` | Verifies the active hostname and `/etc/hosts`. |

## Variables

`inventory/group_vars/all/hostname.yml`:

- `hostname_name` - hostname for this installation.

`defaults/main.yml`:

- `hostname_hosts` - local resolution entries rendered into `/etc/hosts`.

This role has no package sets and therefore no `packages.yml`.

## Templates

- `templates/hosts.j2` renders `/etc/hosts`.
