# network_stack

Configures the Fedora networking stack: Netplan with systemd-networkd, systemd-resolved, Intel Wi-Fi firmware, SELinux contexts and kernel networking tunables. It also performs the one-time migration away from NetworkManager.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `network_stack:packages`, `network_stack:install` | Installs Netplan, networkd, resolved, firmware and tools. |
| `selinux.yml` | `network_stack:selinux` | Adds SELinux file contexts for Netplan WPA runtime files. |
| `wifi.yml` | `network_stack:wifi` | Reloads firmware and waits for the Wi-Fi interface. |
| `sysctl.yml` | `network_stack:sysctl` | Loads BBR/fq modules and deploys `90-network-stack.conf`. |
| `resolved.yml` | `network_stack:resolved` | Enables systemd-resolved and repoints `/etc/resolv.conf`. |
| `netplan.yml` | `network_stack:netplan` | Deploys and validates the Netplan YAML. |
| `migration.yml` | `network_stack:migration` | Migrates NetworkManager to systemd-networkd with rollback. |
| `validation.yml` | `network_stack:validation` | Checks packages, interfaces, routing, DNS and sysctls. |

## Variables

`defaults/main.yml`:

- `network_stack_package_sets` - package sets, including the removed NetworkManager Netplan backend.
- `network_stack_tcp_congestion_control` - TCP congestion control algorithm.
- `network_stack_default_qdisc` - default queueing discipline.
- `network_stack_rmem_max`, `network_stack_wmem_max` - maximum socket buffers.
- `network_stack_tcp_rmem`, `network_stack_tcp_wmem` - TCP autotuning triples.

`inventory/group_vars/all/network_stack.yml`:

- `network_stack_interface` - primary wired interface.
- `network_stack_wifi_interface` - wireless interface.
- `network_stack_wifi_enabled` - enable the wireless configuration.
- `network_stack_dhcp4`, `network_stack_dhcp6`, `network_stack_accept_ra` - wired address policy.
- `network_stack_wifi_dhcp4`, `network_stack_wifi_dhcp6`,
  `network_stack_wifi_accept_ra` - wireless address policy.

`inventory/group_vars/all/wifi.yml` (Vault) provides
`network_stack_wifi_ssid` and `network_stack_wifi_password`.

## Templates

- `templates/10-razorwing.yaml.j2` - Netplan configuration.
- `templates/90-network-stack.conf.j2` - kernel networking tunables.
- `templates/modules-load.conf.j2` - persistent BBR and fq kernel modules.
- `templates/netplan-configure-selinux.conf.j2` - SELinux restore drop-in.
- `templates/netplan-wpa-ordering.conf.j2` - Netplan WPA ordering drop-in.

## Migration

`network_stack:migration` stops and disables NetworkManager, starts networkd and resolved, applies Netplan and verifies connectivity. On failure it attempts to restore NetworkManager and stops the play. After a successful migration the NetworkManager packages are removed, so subsequent runs skip the block.
