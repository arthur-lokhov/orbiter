# filesystem

Configures ZRAM swap and periodic filesystem trimming.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `filesystem:packages`, `filesystem:install` | Installs the ZRAM generator. |
| `zram.yml` | `filesystem:zram` | Deploys `/etc/systemd/zram-generator.conf`. |
| `fstrim.yml` | `filesystem:fstrim` | Enables and starts `fstrim.timer`. |
| `validation.yml` | `filesystem:validation` | Verifies the ZRAM config and trim timer. |

## Variables

`defaults/main.yml`:

- `filesystem_package_sets` - ZRAM generator packages.
- `filesystem_zram_size` - ZRAM size expression (`ram / 2`).
- `filesystem_zram_compression` - ZRAM compression algorithm (`zstd`).

## Templates

- `templates/zram-generator.conf.j2` deploys the ZRAM configuration.
