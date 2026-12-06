# nvidia

Installs the official NVIDIA desktop driver with the Open Kernel Module, builds the DKMS module for the running kernel and configures module options.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `detect.yml` | `always`, `nvidia:detect` | Detects NVIDIA PCI devices and the active driver. |
| `preflight.yml` | `nvidia:preflight` | Validates distribution, architecture and repository match. |
| `repository.yml` | `nvidia:repository` | Deploys the official CUDA repository file. |
| `packages.yml` | `nvidia:packages`, `nvidia:install` | Installs the canonical driver package sets. |
| `build.yml` | `nvidia:build` | Verifies kernel headers and builds the DKMS module. |
| `modules.yml` | `nvidia:modules` | Deploys `/etc/modprobe.d/nvidia.conf`. |
| `validation.yml` | `nvidia:validation` | Verifies packages, module license and reboot requirement. |

## Variables

`defaults/main.yml`:

- `nvidia_package_sets` - kernel development dependencies and driver packages.
- `nvidia_repository_distribution` - NVIDIA repository Fedora release.
- `nvidia_repository_arch` - repository architecture.
- `nvidia_allow_unsupported_fedora` - default repository mismatch policy.
- `nvidia_disable_nouveau` - blacklist Nouveau.
- `nvidia_enable_drm_modeset` - enable `nvidia_drm` modeset.

`inventory/group_vars/all/nvidia.yml`:

- `nvidia_enabled` - install the driver on this machine.
- `nvidia_allow_unsupported_fedora` - explicit per-installation override.

## Templates

- `templates/modprobe.conf.j2` renders `/etc/modprobe.d/nvidia.conf`.

## Notes

The role is skipped when no NVIDIA GPU is detected. `Rebuild initramfs` is the handler. The reboot requirement is reported through `nvidia_reboot_required`.
