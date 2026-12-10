# remote_access

Installs the clients used to reach remote machines: the OpenSSH client material and Remmina with its RDP and VNC plugins. The role is client-only. It does not enable `sshd`, run an xrdp server or start a VNC server.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `remote_access:packages`, `remote_access:install` | Installs the OpenSSH client and Remmina with the RDP and VNC plugins. |
| `ssh.yml` | `remote_access:ssh` | Deploys the SSH keys, `config` and `config.d` fragments. |
| `validation.yml` | `remote_access:validation` | Verifies the packages, SSH files and client binaries. |

## Variables

`defaults/main.yml`:

- `remote_access_package_sets` - SSH client and Remmina packages.

`inventory/group_vars/all/remote_access.yml`:

- `remote_access_ssh_private_keys` - private keys deployed from `files/ssh/keys`.
- `remote_access_ssh_public_keys` - public keys deployed from `files/ssh/keys`.
- `remote_access_ssh_config_files` - fragments deployed from `files/ssh/config.d`.

`inventory/group_vars/all/features.yml`:

- `remote_access_enabled` - run this role in playbook 03.

## SSH material

`files/ssh/` contains a verbatim copy of the user's SSH setup:

- `config` - main configuration with the `config.d` includes.
- `config.d/` - personal, work, Git and global fragments.
- `keys/` - passphrase-protected private keys and their public halves.

The role creates `~/.ssh/control` for `ControlPath` sockets and deploys `~/.ssh/config.d`, which is what the main `config` includes. OpenSSH has no `control.d` include.

The private keys are already protected with a passphrase, but the whole tree is still a secret. Encrypt it with Ansible Vault before committing:

```sh
ansible-vault encrypt roles/remote_access/files/ssh/config \
  roles/remote_access/files/ssh/config.d/*.conf \
  roles/remote_access/files/ssh/keys/*
```

## RDP and VNC

Remmina is the primary client for both protocols:

- `remmina` - the graphical client.
- `remmina-plugins-rdp` - the RDP protocol plugin.
- `remmina-plugins-vnc` - the VNC protocol plugin.

Create a Remmina connection profile, choose `RDP` or `VNC`, then enter the remote host, port, username and password.

Remmina connects to an existing RDP or VNC server. Nothing has to be installed on the remote side when the provider exposes a raw RDP or VNC endpoint. If a provider only offers a browser-based console, a native client cannot connect directly to it.

## Validation

Validation checks the installed packages, the SSH key ownership and modes, `ssh -G` parsing, and the presence of `/usr/bin/ssh` and `/usr/bin/remmina`.
