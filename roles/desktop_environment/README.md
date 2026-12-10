# desktop_environment

Installs the i3 desktop environment, fonts and user configuration.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `desktop_environment:packages`, `desktop_environment:install` | Installs desktop packages and Noto fonts. |
| `fonts.yml` | `desktop_environment:fonts` | Installs the Ubuntu Mono Nerd Font. |
| `directories.yml` | `desktop_environment:directories` | Creates config and XDG user directories. |
| `configure.yml` | `desktop_environment:configure` | Renders the application configuration files. |
| `autostart.yml` | `desktop_environment:autostart` | Disables the system NetworkManager applet autostart through a user XDG override. |
| `session.yml` | `desktop_environment:session` | Installs the user systemd session units. |
| `wallpaper.yml` | `desktop_environment:wallpaper` | Copies the wallpaper. |
| `validation.yml` | `desktop_environment:validation` | Verifies packages, configuration files and the font. |

## Variables

`defaults/main.yml`:

- `desktop_environment_package_sets` - i3, status bar, utilities and fonts.
- `desktop_environment_font_url` - Nerd Font release archive.
- `desktop_environment_font_archive` - `/tmp` download path, always removed.
- `desktop_environment_font_dir` - system font directory.
- `desktop_environment_font_marker` - file used for idempotence and validation.

`inventory/group_vars/all/desktop.yml`:

- `desktop_font_family`, `desktop_font_size`, `desktop_cursor_size` - shared desktop visual preferences.

`inventory/group_vars/all/workstation.yml` and the shared workstation facts provide the account, home directory and primary group.

## Templates

- `templates/i3/config.j2`
- `templates/autostart/nm-applet.desktop.j2`
- `templates/i3-session.target.j2`
- `templates/dunst/config.ini.j2`
- `templates/kitty/kitty.conf.j2`
- `templates/picom/config.j2`
- `templates/py3status/config.j2`
- `templates/rofi/config.rasi.j2`
- `templates/rofi/theme.rasi.j2`
- `templates/sxhkd/sxhkdrc.j2`
- `templates/systemd/user/*.service.j2`
- `templates/user-dirs.dirs.j2`
- `templates/bin/terminal.j2`
- `templates/desktop/kitty.desktop.j2`

## NetworkManager applet

The NetworkManager applet is started directly by i3 with `GTK_THEME=Orbiter-Dark`, ensuring its GTK3 interface uses the desktop theme.

The system-provided `/etc/xdg/autostart/nm-applet.desktop` is disabled for the workstation user through `~/.config/autostart/nm-applet.desktop` with `Hidden=true`. This prevents `dex-autostart` from launching a second instance.

Other XDG autostart applications continue to be started by `dex-autostart`.

## Screenshots

Flameshot runs as `flameshot.service` in `i3-session.target`. i3 has no working
XDG desktop portal backend, so the role sets `useX11LegacyScreenshot=true` in
`~/.config/flameshot/flameshot.ini` to make Flameshot use Qt's native X11
capture instead of the portal. `Alt+S` opens the capture UI and `Alt+Shift+S`
captures the current monitor to `~/Pictures`.

## Operations

The font archive is downloaded to `/tmp` and removed in an `always` block. `Refresh the font cache` is the role handler.

After changing the i3 startup configuration or the XDG autostart override, restart the i3 session to apply the changes.

