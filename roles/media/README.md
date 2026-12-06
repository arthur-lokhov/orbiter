# media

Installs the full RPM Fusion FFmpeg stack and multimedia applications.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `migration.yml` | `media:migration` | Swaps Fedora `ffmpeg-free` for RPM Fusion `ffmpeg`. |
| `packages.yml` | `media:packages`, `media:install` | Installs the canonical multimedia package sets. |
| `validation.yml` | `media:validation` | Verifies FFmpeg, encoders and installed packages. |

## Variables

`inventory/group_vars/all/features.yml`:

- `media_enabled` - run this role in playbook 03.

`defaults/main.yml`:

- `media_package_sets` - FFmpeg, the `@multimedia` group, GStreamer plugins, VA-API tools and media applications. The group set disables weak dependencies and excludes `PackageKit-gstreamer-plugin`.

## Notes

The FFmpeg swap only runs when `ffmpeg-free` is installed and `ffmpeg` is not. It uses `--allowerasing` and is therefore treated as a migration step.
