# observability

Installs a loopback-only VictoriaMetrics, VictoriaLogs and Grafana stack plus the exporters needed to understand system load during gaming and neural-network testing. The whole stack is capped by a dedicated systemd slice at 2 GiB.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `observability:packages`, `observability:install` | Installs Grafana, `grafana-selinux`, node_exporter, `systemd-journal-upload` and prerequisites. |
| `install.yml` | `observability:install` | Downloads, verifies and installs the pinned VictoriaMetrics, VictoriaLogs, vlagent and NVIDIA exporter binaries. |
| `selinux.yml` | `observability:selinux`, `observability:install`, `observability:journald`, `observability:grafana` | Labels the VictoriaMetrics/VictoriaLogs ports and installs the local Grafana-to-VictoriaLogs policy module. |
| `journald.yml` | `observability:journald` | Configures journald retention, the journald upload endpoint and the upload resource limits. |
| `vlagent.yml` | `observability:vlagent` | Deploys the file-log collector. |
| `configure.yml` | `observability:configure` | Deploys the memory slice, scrape configuration, service units and node exporter arguments. |
| `grafana.yml` | `observability:grafana` | Deploys `grafana.ini`, provisioning, dashboards and the VictoriaLogs datasource plugin. |
| `services.yml` | `observability:services` | Enables and starts the stack and waits for its HTTP endpoints. |
| `grafana_password.yml` | `observability:grafana` | Resets the Grafana administrator password when the configured secret changes. |
| `validation.yml` | `observability:validation` | Verifies packages, binaries, services, endpoints, loopback binding, retention and the memory budget. |

## Data flow

- `systemd-journal-upload` sends journald, kernel/dmesg and audit messages to `POST /insert/journald/upload` (the uploader appends `/upload` to the configured `/insert/journald` URL) on VictoriaLogs.
- `vlagent` follows `/var/log/dnf5.log*`, `/var/log/dnf.rpm.log*`, `/var/log/Xorg.*.log*` and `/var/log/ly.log*` and writes them to VictoriaLogs with the native protocol.
- VictoriaMetrics scrapes `node_exporter` and `nvidia_gpu_exporter` directly with `-promscrape.config`; there is no separate `vmagent`.
- Grafana reads both stores locally and is not exposed beyond `127.0.0.1`.

## SELinux

The stack uses custom loopback ports, so the role manages the policy instead of asking the administrator to disable SELinux:

- `8428/tcp` (VictoriaMetrics) is labeled `http_port_t`, which lets `grafana_t` proxy Prometheus queries.
- `9428/tcp` (VictoriaLogs) is labeled `journal_remote_port_t` because `systemd-journal-upload` only connects to that type.
- `files/observability_grafana_journal_remote.te` compiles a small local module that also lets `grafana_t` connect to `journal_remote_port_t`. Without it, Grafana datasource queries against VictoriaLogs are denied.
- Grafana files are relabeled with `restorecon` after provisioning and plugin installation, so the packaged `grafana_t` domain can read `/etc/grafana` and `/var/lib/grafana`.

## Variables

`inventory/group_vars/all/features.yml`:

- `observability_enabled` - run this role in playbook 03.

`inventory/group_vars/all/observability.yml`:

- `observability_metrics_retention` - VictoriaMetrics retention, default `365d`.
- `observability_metrics_max_disk` - VictoriaMetrics disk ceiling, default `20GB`.
- `observability_logs_retention` - VictoriaLogs retention, default `30d`.
- `observability_logs_max_disk` - VictoriaLogs disk ceiling, default `20GB`.
- `observability_journald_max_use` - local journal buffer size.
- `observability_journald_max_retention` - local journal time limit.
- `observability_journald_rate_limit_burst` - journald rate-limit burst.
- `observability_grafana_admin_password` - optional Vault-managed Grafana password. Unset or empty (the role default) generates a host-local password.
- `observability_vlagent_files` - ordered glob/exclude pairs collected by vlagent. Each include glob is paired positionally with its exclude glob.

`defaults/main.yml`:

- `observability_artifacts` - pinned upstream releases, checksums, asset names and installed binary names.
- `observability_listen_address` - fixed loopback address.
- `observability_*_port` - loopback ports for each component.
- `observability_memory_high`, `observability_memory_max` - systemd slice limits.
- `observability_memory_limits` - per-service `MemoryMax` values.
- `observability_node_exporter_args` - node exporter collector flags (the listen address is added by the template).
- `observability_nvidia_exporter_args` - NVML, compute and graphics process collector flags (the listen address and interval are added by the template).
- `observability_selinux_dir`, `observability_selinux_policy_name` - location and name of the local SELinux policy module.
- `observability_package_sets` - distribution packages.

## Templates

- `templates/observability.slice.j2`
- `templates/victoria-metrics.service.j2`
- `templates/victoria-logs.service.j2`
- `templates/vlagent.service.j2`
- `templates/nvidia-gpu-exporter.service.j2`
- `templates/journald.conf.j2`
- `templates/journal-upload.conf.j2`
- `templates/journal-upload.service.conf.j2`
- `templates/scrape.yml.j2`
- `templates/node-exporter.default.j2`
- `templates/node-exporter.service.conf.j2`
- `templates/grafana.ini.j2`
- `templates/grafana-server.sysconfig.j2`
- `templates/grafana-datasources.yml.j2`
- `templates/grafana-dashboards.yml.j2`
- `templates/grafana-server.service.conf.j2`

## Files

- `files/observability_grafana_journal_remote.te` - local SELinux policy source.
- `files/dashboards/system-overview.json` - system and GPU dashboard.
- `files/dashboards/logs.json` - VictoriaLogs dashboard.

## Memory budget

| Service | `MemoryMax` |
| --- | --- |
| VictoriaMetrics | 512M |
| VictoriaLogs | 512M |
| Grafana | 448M |
| vlagent | 128M |
| `systemd-journal-upload` | 64M |
| `prometheus-node-exporter` | 64M |
| `nvidia-gpu-exporter` | 96M |

The sum is 1824 MiB. `observability.slice` uses `MemoryHigh=1536M` and `MemoryMax=2G`, so the kernel throttles and then reclaims before the installation exceeds its 2 GiB budget.

## Access

Grafana listens on `127.0.0.1:3000`. Open an SSH tunnel from another machine:

```sh
ssh -L 3000:127.0.0.1:3000 <workstation>
```

When `observability_grafana_admin_password` is empty, the generated password is stored on the host in `/etc/grafana/observability-admin-password`:

```sh
sudo cat /etc/grafana/observability-admin-password
```

To manage the password declaratively, create an encrypted variables file:

```sh
ansible-vault create inventory/group_vars/all/observability_vault.yml
```

and put the single variable inside it:

```yaml
observability_grafana_admin_password: "choose-a-strong-password"
```

The role default is empty, so the vaulted value takes precedence without any
ordering assumptions between group variable files.

## Validation

Validation checks installed packages, pinned binaries, configuration paths, service activity and enablement, the VictoriaMetrics/VictoriaLogs/node exporter/NVIDIA exporter/Grafana endpoints, loopback-only binding, configured retention flags, the SELinux HTTP and journal-remote port labels, the local SELinux policy module and the current memory usage of `observability.slice`.

## Dashboards

- `files/dashboards/system-overview.json` - CPU, load, memory, swap, disk, network, pressure and NVIDIA GPU metrics, including per-process graphics and compute usage.
- `files/dashboards/logs.json` - all logs, errors, kernel/dmesg, DNF/RPM and Xorg.
