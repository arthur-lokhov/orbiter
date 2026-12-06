# xray

Installs the upstream Xray release and manages its service, configuration and proxy validation. Xray provides the local HTTP proxy used by every installation task in this repository.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `xray:packages`, `xray:install` | Installs the canonical `xray_package_sets` prerequisites. |
| `install.yml` | `xray:install` | Runs the upstream release script when the binary is absent. |
| `configure.yml` | `xray:configure` | Deploys the Vault-encrypted `files/config.json`. |
| `service.yml` | `xray:service` | Creates the log directory and manages `xray.service`. |
| `validation.yml` | `xray:validation` | Checks the binary, configuration, service and proxy exit city. |

## Variables

`defaults/main.yml`:

- `xray_package_sets` - prerequisite package sets (`curl`, `tar`, `jq`).
- `xray_install_url` - upstream release installer URL.
- `xray_installer_path` - `/tmp` download path, removed after installation.
- `xray_binary_path` - installed binary path.
- `xray_config_path` - managed configuration path.

`inventory/group_vars/all/xray.yml`:

- `xray_manage_config` - deploy and validate `config.json`.
- `xray_service_enabled` - enable `xray.service`.

The configuration itself is the Vault-encrypted `roles/xray/files/config.json`. It is copied as a static file, not rendered, so it carries no template header.

## Bootstrap caveat

Xray is the local proxy. Until the service is running, tasks that use `proxy_env` cannot reach `127.0.0.1:10809`. On a machine without a running Xray, set `proxy_enabled: false` for the initial run (or install Xray manually), then restore `proxy_enabled: true`.

## Validation

Validation requires an active service and, when the proxy is enabled, checks that the exit city reported by `https://ipinfo.io/json` is `Amsterdam`.
