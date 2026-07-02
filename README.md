# Ansible Role: users

[![CI](https://github.com/tjg-homelab/ansible-role-users/actions/workflows/ci.yml/badge.svg)](https://github.com/tjg-homelab/ansible-role-users/actions/workflows/ci.yml)

Declaratively manage login users on Debian and RedHat family systems: accounts,
login shells, admin-group (`sudo`/`wheel`) membership, and authorized SSH keys.

This role does **one** job — users and their keys. Baseline packages live in
[`ansible-role-base`](https://github.com/tjg-homelab/ansible-role-base); hardening
is delegated to the [`devsec.hardening`](https://github.com/dev-sec/ansible-collection-hardening)
collection. Run them **base → users → hardening**, never hardening before users,
or SSH hardening can lock you out before the key-based accounts exist.

## Requirements

- Debian 12/13, Ubuntu 22.04/24.04, or Enterprise Linux 9
- The `ansible.posix` collection (for `authorized_key`)

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `users_list` | `[]` | List of users to manage (see schema below) |
| `users_default_shell` | `/bin/bash` | Shell used when a user omits `shell` |
| `users_admin_group_debian` | `sudo` | Admin group on Debian/Ubuntu |
| `users_admin_group_redhat` | `wheel` | Admin group on RedHat/EL |
| `users_authorized_keys_exclusive` | `false` | Prune keys not listed for a user |

### `users_list` entry schema

```yaml
users_list:
  - name: deployer          # required — login name
    state: present          # optional — present (default) or absent
    admin: true             # optional — add to the OS admin group
    shell: /bin/bash        # optional — defaults to users_default_shell
    groups: [docker]        # optional — extra supplementary groups (appended)
    ssh_keys:               # optional — authorized public keys
      - "ssh-ed25519 AAAA... deployer@laptop"
```

Users with `state: absent` are removed (including their home directory). Keys are
never committed to the role — supply them from your inventory or Vault.

## Example Playbook

```yaml
- hosts: all
  roles:
    - role: users
      vars:
        users_list:
          - name: deployer
            admin: true
            ssh_keys:
              - "{{ vault_deployer_pubkey }}"
          - name: olduser
            state: absent
```

Installing via `requirements.yml`:

```yaml
roles:
  - name: users
    src: https://github.com/tjg-homelab/ansible-role-users.git
    version: v1.0.0
```

## Testing

Molecule (Docker driver) runs against Debian 12, Ubuntu 24.04, and Rocky Linux 9
(covering both `sudo` and `wheel` admin groups). It verifies home/`.ssh`
creation and permissions, key installation, that a keyless user gets no `.ssh`
directory, and that only `admin: true` users join the admin group.

```bash
pip install ansible-core molecule molecule-plugins[docker] docker
ansible-galaxy collection install community.docker ansible.posix
molecule test
```

## License

MIT

## Author

Rodney Nissen ([The Jira Guy](https://thejiraguy.com)) — Senior Atlassian
Consultant & Jira Architect.
