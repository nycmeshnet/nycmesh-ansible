# ssh_keys

Installs the shared set of trusted SSH keys in a user's `authorized_keys` file.

Every NYC Mesh host that accepts interactive SSH should use this role instead of
hard-coding keys in a host-specific role, so keys stay identical across hosts and
there is only one place to add, rotate, or revoke a key.

## Usage

```yaml
- name: DNS servers
  hosts: dns
  become: true
  roles:
    - role: nycmesh.common.ssh_keys
```

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `ssh_keys_user` | `debian` | User whose `~/.ssh/authorized_keys` is managed |
| `ssh_keys_trusted` | shared key list | Keys applied to every host using the role |
| `ssh_keys_extra` | `[]` | Keys added for a specific host or group |
| `ssh_keys_remove` | `[]` | Keys to delete (retired or revoked keys) |

Keys are added with `ansible.posix.authorized_key`, which is idempotent and
appends to the existing file, so keys added by other tools (cloud providers,
automation) are left alone.
