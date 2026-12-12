# Orbiter

Declarative Ansible configuration for a single Fedora workstation (`razorwing`). The repository manages the base system, networking, X11, the NVIDIA driver, the i3 desktop, themes and a small set of optional workloads.

This README is the contract for every change. It is written to be sufficient context for a human or an AI agent that has never seen the repository before.

## Quick start

```sh
# Parse without touching the machine.
ansible-playbook playbooks/01-reconfigure-workstation.yml --syntax-check

# Run in order.
ansible-playbook playbooks/01-reconfigure-workstation.yml --ask-vault-pass
ansible-playbook playbooks/02-desktop-configuration.yml --ask-vault-pass
ansible-playbook playbooks/03-optional-settings.yml --ask-vault-pass
```

The inventory uses a local connection. Every play runs with `serial: 1` and `any_errors_fatal: true`. The Vault password is required for:

- `inventory/group_vars/all/wifi.yml`
- `roles/xray/files/config.json`
- `roles/remote_access/files/ssh/` (after the initial encryption)

Never decrypt, rewrite or commit these files with plaintext content. The `remote_access` material is copied in plaintext for the initial hand-off and must be encrypted before the first commit.

## Repository layout

```text
.
├── ansible.cfg
├── inventory/
│   ├── hosts.yml
│   └── group_vars/all/          # values specific to this installation
├── playbooks/
│   ├── 01-reconfigure-workstation.yml
│   ├── 02-desktop-configuration.yml
│   ├── 03-optional-settings.yml
│   ├── README.md
│   └── tasks/                   # shared preflight and account facts
└── roles/
    └── <role>/
        ├── README.md
        ├── defaults/main.yml    # external-world defaults
        ├── handlers/main.yml    # only when handlers are needed
        ├── files/               # static files and Vault payloads
        ├── templates/           # Jinja templates with managed headers
        └── tasks/
            ├── main.yml         # imports only
            ├── packages.yml     # canonical package logic
            ├── <step>.yml       # one task file per concern
            └── validation.yml   # mandatory
```

There is no `roles/<role>/vars/` directory. Role variables live in `defaults/main.yml`; installation-specific values live in `inventory/group_vars/all/`.

## Variable placement rules

Classify every variable before adding it.

1. **Installation-specific value -> `inventory/group_vars/all/<topic>.yml`.** Examples: hostname, interfaces, Wi-Fi policy, whether NVIDIA is installed, repository mirrors, Git identity, desktop font preferences, optional-role toggles, Podman prune schedule.
2. **External-world default -> `roles/<role>/defaults/main.yml`.** Values that change when the distribution, an upstream project or hardware defaults change, at most about once a month. Examples: package names, upstream release URLs, pinned tool versions, kernel tunables, DNF options.
3. **Immutable value -> explicit in the task file.** Paths, service names, unit names, ownership, modes and the small set of values that are part of the design rather than configuration. Do not invent a variable for a literal that never changes.

Rules:

- Do not duplicate a variable between `defaults` and `group_vars` unless the default is an intentional fallback that the installation overrides (for example `nvidia_allow_unsupported_fedora`).
- Do not put secrets in `defaults`.
- Do not add a role-local `vars/` file.
- Name role variables with the role prefix: `<role>_<thing>`.
- Shared values use the existing shared names: `workstation_*`, `proxy_*`, `palette`, `desktop_*`.

## Role template

`tasks/main.yml` contains imports only. It must not contain module logic.

```yaml
---
- name: Install <role> packages
  ansible.builtin.import_tasks: packages.yml
  tags:
    - <role>:packages
    - <role>:install

- name: Configure <role>
  ansible.builtin.import_tasks: configure.yml
  tags:
    - <role>:configure

- name: Validate <role>
  ansible.builtin.import_tasks: validation.yml
  tags:
    - <role>:validation
```

Use one file per concern (`configure.yml`, `repository.yml`, `service.yml`, `build.yml`, `migration.yml`, `fonts.yml`, ...). Split a file when a step needs its own tag or its own error handling.

Every role must have `tasks/validation.yml`. Validation runs last, after `ansible.builtin.meta: flush_handlers` when pending handlers affect the result. Validation must inspect the real system (`stat`, `command`, `assert`, `package_facts`, `systemctl is-active`, ...), not merely repeat a configuration task.

Roles that install packages must contain `tasks/packages.yml` byte-for-byte identical to the canonical file below. Roles with no packages (`hostname`) may omit it.

## Canonical packages.yml

Copy this file verbatim into every role that installs packages. Do not add role-specific branches, extra modules or different loop variables.

```yaml
---
# Canonical package installation logic shared by every Orbiter role.
# Do not add role-specific branches here. Extend <role>_package_sets in
# defaults/main.yml instead.
- name: "Install {{ ansible_role_name }} packages"
  ansible.builtin.dnf:
    name: "{{ item.packages }}"
    state: "{{ item.state | default('present') }}"
    allowerasing: "{{ item.allowerasing | default(false) }}"
    install_weak_deps: "{{ item.install_weak_deps | default(true) }}"
    exclude: "{{ item.exclude | default(omit) }}"
  loop: "{{ query('ansible.builtin.vars', ansible_role_name ~ '_package_sets') | first }}"
  loop_control:
    label: "{{ item.name | default(item.packages | join(', ')) }}"
  when: item.when | default(true) | bool
  environment: "{{ proxy_env }}"
  register: orbiter_package_result
```

The corresponding `defaults/main.yml` value is a list of package sets:

```yaml
<role>_package_sets:
  - name: Human-readable set name
    packages:
      - package-one
      - package-two
    state: present            # optional, default present
    allowerasing: false       # optional, default false
    install_weak_deps: true   # optional, default true
    exclude: []               # optional
    when: true                # optional, default true
```

Never call `ansible.builtin.dnf` directly for ordinary package installation. The only justified exceptions are:

- release packages that must be downloaded to a temporary directory first (`dnf/tasks/rpmfusion.yml`);
- the one-time FFmpeg swap (`media/tasks/migration.yml`);
- an optional package installed only when it is available (`desktop_theme/tasks/optional_packages.yml`).

## Tags

Use two forms only:

- Playbook role entries use the bare role name: `xray`, `dnf`, `nvidia`.
- Imported task files use `<role>:<filename-stem>`: `containers:cleanup`, `nvidia:install`, `nvidia:build`, `network_stack:netplan`, `desktop_theme:settings`.

`packages.yml` always receives both `<role>:packages` and `<role>:install`. Validation always receives `<role>:validation`. The `always` tag is reserved for the shared preflight and workstation fact imports, plus the read-only `nvidia:detect` import, which must run so that any other NVIDIA tag can rely on `nvidia_gpu_present`.

Do not use free-form tags such as `install`, `config` or `setup`.

## Proxy

`inventory/group_vars/all/network.yml` computes `proxy_env` from `proxy_enabled`, `proxy_url` and `proxy_no_proxy`. Every playbook sets:

```yaml
environment: "{{ proxy_env }}"
```

In addition, every installation, download and repository task must set `environment: "{{ proxy_env }}"` explicitly. This includes `dnf`, `get_url`, `uri` and `git` tasks. RPM Fusion installation additionally asserts that the proxy is enabled and verifies connectivity before downloading.

Bootstrap caveat: `xray` is the local proxy. On a machine where Xray is not running yet, the play-level proxy environment cannot reach `127.0.0.1:10809`. Set `proxy_enabled: false` for the initial run, or install and start Xray manually first, then restore `proxy_enabled: true`. This is the only intentional exception to the proxy rule.

## Temporary files

Temporary and intermediate files belong under `/tmp` and must be removed on every outcome.

- Prefer `ansible.builtin.tempfile` with a `prefix: orbiter-...`.
- Wrap multi-step work in `block` / `always` and remove the directory in `always`, guarded with `when: <register> is defined`.
- When a fixed `/tmp` path is unavoidable (`desktop_environment_font_archive`, `xray_installer_path`), remove it in an `always` block.
- Never write intermediate state to `/var/tmp`, `/opt`, a home directory or a destination directory. Persistent state (`/opt/oomox-gtk-theme`, `/var/lib/desktop-theme`) must be deliberate, not a staging area.

## Idempotence

A second run with unchanged inputs must report `changed=0` for the role.

- Use modules instead of shell commands whenever a module exists.
- Use `creates`, `removes`, `args.creates` or a preceding `stat` for one-time commands.
- Set `changed_when: false` for read-only commands.
- Set `changed_when: true` only for commands whose success is itself the change.
- Guard migrations with a real condition (for example the package that is being replaced) and assert that a partial previous run is safe to continue.
- Do not use `ignore_errors`. Use `failed_when` narrowly and only for probing.

## Managed file headers

Every Jinja template starts with the appropriate comment syntax and these four facts:

```text
Managed by Ansible.
Source: <repository-relative template path>
Regenerate: ansible-playbook playbooks/<playbook>.yml --tags <role>:<task>
Do not edit this file manually.
```

Examples:

```jinja
# Managed by Ansible.
# Source: roles/network_stack/templates/90-network-stack.conf.j2
# Regenerate: ansible-playbook playbooks/01-reconfigure-workstation.yml --tags network_stack:sysctl
# Do not edit this file manually.
```

```css
/* Managed by Ansible. */
/* Source: roles/desktop_environment/templates/rofi/theme.rasi.j2 */
/* Regenerate: ansible-playbook playbooks/02-desktop-configuration.yml --tags desktop_environment:configure */
/* Do not edit this file manually. */
```

Use `#` for shell/YAML/INI-style files, `!` for X resources, `/* ... */` for Rasi/CSS-style files and `<!-- ... -->` for XML/SVG. When the file format requires a shebang or an XML declaration, keep it first and put the managed header immediately after it.

The `Source` path and `Regenerate` tag must be the ones that actually deploy the template. Do not copy a header from another role.

## Facts and deprecated patterns

Strictly avoid deprecated or ambiguous Ansible patterns:

- Use `ansible_facts['key']`, never injected top-level names such as `ansible_distribution`.
- Use `ansible_role_name`, never the legacy `role_name`.
- For dynamic variable names, use `query('ansible.builtin.vars', variable_name) | first`; never access the internal `vars` dictionary using bracket notation.
- Use fully qualified module names: `ansible.builtin.dnf`, `ansible.builtin.systemd_service`, `ansible.builtin.import_tasks`. Do not mix `dnf` and `dnf5`; the canonical package module is `ansible.builtin.dnf`.
- Use `ansible.builtin.import_tasks` for static imports. Do not use the old `include` action.
- Use `loop`, not `with_items` / `with_dict`.
- Compare booleans with `| bool`; do not rely on implicit string truthiness.
- Do not parse `getent` output inside a role. The shared `playbooks/tasks/workstation_facts.yml` publishes `workstation_uid`, `workstation_gid`, `workstation_home` and `workstation_group`.
- Do not use `ansible.builtin.package` when the target is specifically Fedora DNF5; the canonical package file uses `dnf`.

## Roles

| Role | Playbook | Purpose | README |
| --- | --- | --- | --- |
| `xray` | 01 | Local proxy service. | [roles/xray](roles/xray/README.md) |
| `dnf` | 01 | DNF5, repositories, RPM Fusion, automatic updates. | [roles/dnf](roles/dnf/README.md) |
| `etckeeper` | 01 | Git history for `/etc`. | [roles/etckeeper](roles/etckeeper/README.md) |
| `network_stack` | 01 | Netplan with NetworkManager, VPN plugins, Wi-Fi, sysctls. | [roles/network_stack](roles/network_stack/README.md) |
| `opendoas` | 01 | OpenDoas and the `sudo` shim. | [roles/opendoas](roles/opendoas/README.md) |
| `filesystem` | 01 | ZRAM and periodic trim. | [roles/filesystem](roles/filesystem/README.md) |
| `hostname` | 01 | Hostname and `/etc/hosts`. | [roles/hostname](roles/hostname/README.md) |
| `shell` | 01 | Zsh, plugins, prompt, aliases and mise. | [roles/shell](roles/shell/README.md) |
| `xorg` | 02 | Xorg X11 server. | [roles/xorg](roles/xorg/README.md) |
| `display_manager` | 02 | Ly display manager. | [roles/display_manager](roles/display_manager/README.md) |
| `nvidia` | 02 | NVIDIA driver and DKMS module. | [roles/nvidia](roles/nvidia/README.md) |
| `desktop_environment` | 02 | i3, fonts and user configuration. | [roles/desktop_environment](roles/desktop_environment/README.md) |
| `desktop_theme` | 02 | GTK, Kvantum, icons and cursors. | [roles/desktop_theme](roles/desktop_theme/README.md) |
| `gamerun` | 03 | Steam, GameMode and GE-Proton. | [roles/gamerun](roles/gamerun/README.md) |
| `media` | 03 | RPM Fusion FFmpeg and multimedia. | [roles/media](roles/media/README.md) |
| `containers` | 03 | Rootless Podman and image pruning. | [roles/containers](roles/containers/README.md) |
| `remote_access` | 03 | SSH client material and the Remmina RDP/VNC client. | [roles/remote_access](roles/remote_access/README.md) |
| `observability` | 03 | Loopback-only VictoriaMetrics, VictoriaLogs, Grafana and exporters. | [roles/observability](roles/observability/README.md) |

Playbook details are in [playbooks/README.md](playbooks/README.md).

## Inventory map

All installation values are under `inventory/group_vars/all/`:

| File | Contents |
| --- | --- |
| `workstation.yml` | Workstation user, target distribution and major version. |
| `features.yml` | `gamerun_enabled`, `media_enabled`, `containers_enabled`, `remote_access_enabled`, `observability_enabled`. |
| `network.yml` | Proxy settings and computed `proxy_env`. |
| `wifi.yml` | Vault-encrypted Wi-Fi SSID and password. |
| `network_stack.yml` | Interfaces, DHCP/router-advertisement policy. |
| `hostname.yml` | Hostname. |
| `nvidia.yml` | `nvidia_enabled`, unsupported-Fedora override. |
| `display_manager.yml` | Display manager virtual terminal. |
| `desktop.yml` | Shared font family, font size and cursor size. |
| `palette.yml` | Shared color palette. |
| `dnf.yml` | Repository mirrors, RPM Fusion and automatic-update policy. |
| `etckeeper.yml` | Git identity and daily-commit policy. |
| `opendoas.yml` | OpenDoas rules. |
| `xray.yml` | Xray configuration and service toggles. |
| `containers.yml` | Podman image prune schedule and retention. |
| `remote_access.yml` | SSH client keys and configuration. |
| `observability.yml` | Metrics/log retention, journald policy, Grafana password and vlagent file globs. |

## Adding or changing a role

Use this checklist:

1. Add `roles/<role>/defaults/main.yml` with `<role>_package_sets` when the role installs packages, plus external-world defaults.
2. Copy the canonical `tasks/packages.yml` unchanged.
3. Add one task file per concern and a `tasks/main.yml` with imports and tags.
4. Add `tasks/validation.yml`.
5. Add `handlers/main.yml` only when a change needs a restart or reload, and flush handlers before validation.
6. Add installation-specific values to the matching `inventory/group_vars/all/*.yml`.
7. Add the role to the correct playbook with the bare role-name tag.
8. Add `roles/<role>/README.md` using the same structure as the existing roles.
9. Add managed headers to every new template.
10. Run every playbook with `--syntax-check` and verify tag names with `--list-tags`.

## Checks

```sh
ansible-playbook playbooks/01-reconfigure-workstation.yml --syntax-check
ansible-playbook playbooks/02-desktop-configuration.yml --syntax-check
ansible-playbook playbooks/03-optional-settings.yml --syntax-check

ansible-playbook playbooks/01-reconfigure-workstation.yml --list-tags
ansible-playbook playbooks/02-desktop-configuration.yml --list-tags
ansible-playbook playbooks/03-optional-settings.yml --list-tags
```

`--check` is useful for read-only roles but cannot fully validate migrations, service changes or commands that require a real previous step.
