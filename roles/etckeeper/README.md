# etckeeper

Tracks `/etc` in Git and optionally commits daily.

## Tasks

| File | Tags | Description |
| --- | --- | --- |
| `packages.yml` | `etckeeper:packages`, `etckeeper:install` | Installs Git, etckeeper and the DNF5 integration. |
| `configure.yml` | `etckeeper:configure` | Configures Git, initializes the repository and creates the first commit. |
| `service.yml` | `etckeeper:service` | Enables or disables the daily timer. |
| `validation.yml` | `etckeeper:validation` | Verifies the repository, DNF5 integration and timer. |

## Variables

`defaults/main.yml`:

- `etckeeper_package_sets` - etckeeper and DNF5 integration packages.
- `etckeeper_initial_commit_message` - message for the first repository commit.

`inventory/group_vars/all/etckeeper.yml`:

- `etckeeper_git_name` - local Git author name for `/etc`.
- `etckeeper_git_email` - local Git author email for `/etc`.
- `etckeeper_daily_autocommits` - enable the daily commit timer.

## Notes

The initial commit is only created when the repository has no `HEAD`, so the role remains idempotent. Package-manager transactions are recorded by the `etckeeper-dnf5` plugin.
