# shell

Configures the Fedora login shell: Zsh, its plugins, prompt, aliases and the
mise toolchain.

The role deploys the personal Zsh configuration from `files/` and `templates/`.
Every file that carries colour is rendered from `templates/` with the shared
palette in `inventory/group_vars/all/palette.yml`; the remaining modules are
copied verbatim from `files/`.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `shell:packages`, `shell:install` | Installs Zsh, Git and the CLI utilities used by the configuration. |
| `directories.yml` | `shell:directories` | Creates the XDG configuration and data directories. |
| `login.yml` | `shell:login` | Registers `/usr/bin/zsh` in `/etc/shells` and sets the workstation login shell. |
| `configure.yml` | `shell:configure` | Deploys `~/.zshenv`, the Zsh modules, the palette-driven prompt, completions and FZF theme, the mise configuration and `~/.hushlogin`. |
| `plugins.yml` | `shell:plugins` | Clones and updates the Zsh plugins into `~/.local/share/zsh/plugins`. |
| `mise.yml` | `shell:mise` | Installs the mise release binary and every tool declared in the global configuration. |
| `validation.yml` | `shell:validation` | Verifies packages, configuration files, Zsh syntax, plugins, mise tools and the login shell. |

## Variables

`defaults/main.yml`:

- `shell_package_sets` - Zsh, Git and the CLI utilities the configuration uses.
- `shell_zsh_binary` - login shell registered in `/etc/shells`.
- `shell_zsh_plugin_dir` - XDG data directory for the cloned plugins.
- `shell_zsh_plugins` - GitHub repositories of the Zsh plugins.
- `shell_zsh_plugin_retries` - attempts when a plugin clone is reset by the network.
- `shell_zsh_plugin_delay` - seconds between those attempts.
- `shell_mise_install_url` - upstream mise installer.
- `shell_mise_installer_path` - `/tmp` download path, always removed.
- `shell_mise_binary` - mise executable inside the workstation account.
- `shell_mise_install_retries` - attempts for `mise install` on transient upstream errors.
- `shell_mise_install_delay` - seconds between those attempts.

## Files and templates

Copied verbatim:

- `files/zsh/zshenv` - XDG paths and `ZDOTDIR`.
- `files/zsh/zshrc` - interactive entry point and history settings.
- `files/zsh/env.zsh` - editor, pager and `PATH`.
- `files/zsh/aliases.zsh` - interactive aliases and helpers.
- `files/zsh/plugins.zsh` - plugin loading.
- `files/zsh/init-tools.zsh` - mise and zoxide activation.
- `files/zsh/fzf.zsh` - FZF, `fzf-tab` and syntax highlighting.
- `files/zsh/ssh-agent.zsh` - SSH agent discovery and private-socket fallback.
- `files/mise/config.toml` - global runtimes and CLI tools managed by mise.

Rendered with `palette`:

- `templates/zsh/prompt.zsh.j2` - two-line DevOps prompt.
- `templates/zsh/completions.zsh.j2` - completion paths, styles and colours.
- `templates/fzf/theme.sh.j2` - shared FZF colours.

## Colours

The prompt, the completion messages and the FZF theme take every colour from
`inventory/group_vars/all/palette.yml`, so the shell matches kitty, i3, rofi and
the rest of the desktop. No hex value is written in the role itself.

A literal `%F{#rrggbb}` in a template would open a Jinja comment (`{#`), so the
braces are emitted by the `fg()` macro in `templates/_zsh_colors.j2`:

```jinja
{{ fg(palette.accent) }}    ->    %F{#58a6ff}
```

Colours that the palette defines once are reused through their semantic key
(`accent`, `warning`, `danger`, `success`, `muted`, `foreground`); bright and
dim variants come from `palette.terminal`. Validation fails when a deployed
file still contains template markers or when the palette accent is missing
from the rendered prompt and theme.

## Fedora differences

The configuration comes from the macOS dotfiles and is adapted for Fedora:

- Homebrew and the GNU userland modules are not deployed; Fedora already
  provides GNU utilities under their standard names.
- Apple-specific aliases are replaced by `ss`, `resolvectl`, `lscpu` and
  `free`.
- The SSH agent reuses `SSH_AUTH_SOCK` from the desktop keyring or a systemd
  socket and falls back to a private socket only when nothing is exported.
- The prompt and completion colours come from the shared palette instead of the
  GitHub Dark hex values baked into the macOS dotfiles.

## Aliases

Every alias that calls an external command is registered only when that command
is on `PATH` (`(( $+commands[tool] ))`). A partially installed workstation
therefore never leaves an alias that fails with `command not found`.

`tmux` is intentionally not installed or configured here. The
`desktop_environment` role owns tmux; the `tmas`, `tmks` and `tmls` aliases
become active in new shells once its binary exists.

## mise

mise is not packaged in Fedora. The role installs the official release binary
with the upstream installer into `~/.local/bin/mise` and then runs
`mise install` for the global configuration. The binary is installed once;
upgrade it with `mise self-update`. Re-running `--tags shell:mise` installs tools
that were added to the configuration but does not replace the binary.

Both the installer download and `mise install` are retried
(`shell_mise_install_retries`) when upstream returns a transient error such as
`504 Gateway Timeout`. Already installed tools are skipped between attempts.

## Operations

The login shell change takes effect in new sessions. Log out and back in after
the first run.

```sh
# Deploy the shell configuration only.
ansible-playbook playbooks/01-reconfigure-workstation.yml --tags shell:configure

# Clone or update the Zsh plugins.
ansible-playbook playbooks/01-reconfigure-workstation.yml --tags shell:plugins

# Install mise tools declared in the global configuration.
ansible-playbook playbooks/01-reconfigure-workstation.yml --tags shell:mise
```
