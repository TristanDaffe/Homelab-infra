# hermes

Installs [Hermes Agent](https://hermes-agent.nousresearch.com/docs/) for one user, plus the coding-agent CLIs it can drive (Claude Code by default) and the system packages they need.

Every install runs once (`creates:`): the role sets up a machine, it doesn't update it. Update on the host with `hermes update` and `claude update`.

## Requirements

- Ubuntu 24.04, run with `become: true`, after the `security` role (the user exists).
- Outbound HTTPS to hermes-agent.nousresearch.com, github.com and claude.ai.

## Role variables

See `defaults/main.yaml`:

- `hermes_user`: owner of `~/.hermes` (default: the SSH user).
- `hermes_install_channel`, `hermes_install_args`: installer options. The default skips the provider wizard, computer use and the gateway service.
- `hermes_cli_tools`: list of `{name, install, creates}`; `creates` is relative to the user's home.
- `hermes_pm_packages`: tool binaries for `hermes pm install`.
- `hermes_apt_packages`: system packages.
- `hermes_env`: keys written to `~/.hermes/.env` (secrets, from SOPS), with `no_log`.

## After the first run

On the host, as the user: `hermes setup` (provider and model), `claude` (sign in), then `hermes doctor`.

## Example

```yaml
- hosts: agent_hosts
  become: true
  roles:
    - role: hermes
```
