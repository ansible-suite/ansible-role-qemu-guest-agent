# qemu_guest_agent

1. [Overview](#overview)
1. [Supported platforms](#supported-platforms)
1. [Requirements](#requirements)
1. [Role variables](#role-variables)
     * [qemu_guest_agent_enabled](#qemu_guest_agent_enabled)
1. [Example `requirements.yml` for Ansible site](#example-requirementsyml-for-ansible-site)
1. [Example playbook](#example-playbook)
1. [Development](#development)
1. [License](#license)

# Role: ansible-suite.qemu_guest_agent

## Overview

This role installs and manages `qemu-guest-agent`, the guest tools for virtual
machines running on Proxmox VE (KVM/QEMU).

The role is disabled by default. When enabled, it:

- installs the `qemu-guest-agent` package,
- starts the `qemu-guest-agent` service,
- enables the service to start at boot.

It runs only on hosts where `ansible_facts['virtualization_type']` is `kvm` or
`qemu` and the OS family is Debian or RedHat. Other hosts are skipped.

## Supported platforms

- Red Hat Enterprise Linux and compatible distributions: 8, 9
- Debian: Bullseye, Bookworm
- Ubuntu: Focal, Jammy

## Requirements

- Ansible 2.12 or newer
- `become` privileges to install packages and manage services
- a package manager with access to the `qemu-guest-agent` package

## Role variables

### qemu_guest_agent_enabled

**Boolean**. Whether the role installs and manages the QEMU Guest Agent.
Defaults to `false`.

```yaml
qemu_guest_agent_enabled: true
```

## Example `requirements.yml` for Ansible site

```yaml
---
roles:
  - name: ansible-suite.qemu_guest_agent
    src: git+https://github.com/ansible-suite/ansible-role-qemu-guest-agent.git
```

## Example playbook

```yaml
---
- name: Install QEMU Guest Agent
  hosts: all
  become: true
  vars:
    qemu_guest_agent_enabled: true
  roles:
    - ansible-suite.qemu_guest_agent
```

The variable can also be set in the inventory:

```yaml
qemu_guest_agent_enabled: true
```


## Development

README.md is **not generated manually**. It is assembled from `docs/*.md` and
comments in `defaults/main.yml` (and `vars/*.yml`):

```bash
make        # help
make doc    # regenerate README.md
make lint   # ansible-lint + yamllint
```

Manually maintained sections of the README are in `docs/`. Comments must be in
English. If the role gets `defaults/main.yml` or `vars/`, their comments are
added to the README automatically.


## License

[MIT](LICENSE)

