# containers

Installs the rootless Podman toolchain, configures user lingering and schedules Podman image pruning.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `containers:packages`, `containers:install` | Installs Podman, Buildah, Skopeo, crun and Netavark. |
| `rootless.yml` | `containers:rootless` | Creates user config directories and enables lingering. |
| `cleanup.yml` | `containers:cleanup` | Deploys and enables the image prune timer. |
| `validation.yml` | `containers:validation` | Verifies rootless mode, network backend, runtime and timer. |

## Variables

`inventory/group_vars/all/features.yml`:

- `containers_enabled` - run this role in playbook 03.

`inventory/group_vars/all/containers.yml`:

- `containers_image_prune_schedule` - timer calendar expression.
- `containers_image_prune_retention` - image age threshold.
- `containers_image_prune_random_delay` - timer randomization delay.

`defaults/main.yml`:

- `containers_package_sets` - rootless container packages.

## Templates

- `templates/orbiter-podman-image-prune.service.j2`
- `templates/orbiter-podman-image-prune.timer.j2`

## Validation

Validation asserts rootless mode, the Netavark backend, the crun runtime and an enabled user timer. The user systemd manager is reloaded after unit changes.
