# network_stack

Configures the Fedora networking stack: Netplan with the NetworkManager renderer, NetworkManager, its desktop applet, Intel Wi-Fi firmware, VPN plugins and kernel networking tunables. DNS is handled by systemd-resolved through NetworkManager.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `network_stack:packages`, `network_stack:install` | Installs Netplan, NetworkManager, its desktop applet, Wi-Fi firmware, VPN plugins and tools. |
| `networkmanager.yml` | `network_stack:networkmanager` | Enables and starts NetworkManager. |
| `wifi.yml` | `network_stack:wifi` | Reloads firmware and waits for the Wi-Fi interface. |
| `sysctl.yml` | `network_stack:sysctl` | Loads BBR/fq modules and deploys `90-network-stack.conf`. |
| `netplan.yml` | `network_stack:netplan` | Deploys and validates the Netplan YAML and enables `netplan-configure.service`. |
| `selinux.yml` | `network_stack:selinux` | Configures SELinux context restoration for Netplan and NetworkManager runtime files. |
| `validation.yml` | `network_stack:validation` | Checks packages, the Netplan renderer, NetworkManager, interfaces, routing, DNS and sysctls. |

## Variables

`defaults/main.yml`:

- `network_stack_package_sets` - package sets: Netplan with the NetworkManager renderer, NetworkManager desktop applet, VPN plugins and optional Intel Wi-Fi firmware.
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

- `templates/10-razorwing.yaml.j2` - Netplan configuration with `renderer: NetworkManager`.
- `templates/90-network-stack.conf.j2` - kernel networking tunables.
- `templates/modules-load.conf.j2` - persistent BBR and fq kernel modules.
- `templates/netplan-configure-selinux.conf.j2` - restores SELinux contexts for runtime networking files before NetworkManager starts.

## VPN plugins

The role installs the NetworkManager plugins for OpenVPN, L2TP and Libreswan. WireGuard support is built into NetworkManager on Fedora, so the role installs `wireguard-tools`; Fedora has no `NetworkManager-wireguard` package.

## Validation

The role validates that NetworkManager is active, that Netplan uses the NetworkManager renderer, and that the primary interface has an address, a default route and DNS servers.

