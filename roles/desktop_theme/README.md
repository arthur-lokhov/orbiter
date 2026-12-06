# desktop_theme

Builds and installs the Orbiter GTK, Kvantum, icon and cursor themes and writes the matching user and system settings.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `desktop_theme:packages`, `desktop_theme:install` | Installs theme tooling. |
| `optional_packages.yml` | `desktop_theme:optional_packages` | Installs `nwg-look` when available. |
| `themix.yml` | `desktop_theme:themix` | Generates the GTK theme with Oomox. |
| `kvantum.yml` | `desktop_theme:kvantum` | Installs the Kvantum SVG and theme config. |
| `icons.yml` | `desktop_theme:icons` | Verifies the Papirus Dark icon theme. |
| `cursor.yml` | `desktop_theme:cursor` | Installs the Vimix cursor theme. |
| `settings.yml` | `desktop_theme:settings` | Writes GTK, Qt, Kvantum, cursor and environment settings. |
| `validation.yml` | `desktop_theme:validation` | Verifies generated and user theme files. |

## Variables

`defaults/main.yml`:

- `desktop_theme_package_sets` - Qt/Kvantum/GTK build tooling.
- `desktop_theme_nwg_look_package` - optional GTK settings editor.
- `desktop_theme_oomox_repo` - Oomox GTK theme source repository.
- `desktop_theme_oomox_ref` - source revision (`master`).
- `desktop_theme_state_dir` - generated palette state directory.

`inventory/group_vars/all/desktop.yml`:

- `desktop_font_family`, `desktop_font_size`, `desktop_cursor_size` - shared desktop visual preferences.

The palette comes from `inventory/group_vars/all/palette.yml`.

## Templates

- `templates/oomox-palette.j2` (`desktop_theme:themix`)
- `templates/kvantum-theme.kvconfig.j2`, `templates/Kvantum.svg.j2`
  (`desktop_theme:kvantum`)
- `templates/gtkrc-2.0.j2`, `templates/gtk-settings.ini.j2`,
  `templates/qt5ct.conf.j2`, `templates/qt6ct.conf.j2`,
  `templates/kvantum.kvconfig.j2`, `templates/environment.conf.j2`,
  `templates/xresources.j2`, `templates/cursor-index.theme.j2`
  (`desktop_theme:settings`)

`templates/Kvantum.svg.j2` is large; only its managed header should change. The GTK theme is regenerated only when the Oomox source, the palette or the generated resource bundles change.
