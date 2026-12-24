# ansible-apps_wazuh_agent

[![Galaxy Role](https://img.shields.io/badge/galaxy-apps_wazuh_agent-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/apps_wazuh_agent)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-apps_wazuh_agent.svg)](https://github.com/lotusnoir/ansible-apps_wazuh_agent/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-apps_wazuh_agent?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/apps_wazuh_agent)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/apps_wazuh_agent)](https://galaxy.ansible.com/lotusnoir/apps_wazuh_agent)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Installs the Wazuh security agent from the official apt/yum repository on Linux and enrolls it: the enrollment parameters are given as environment variables to the package installation scripts.

Adds the repository and its signing key, installs the package and starts the service. The agent is configured and enrolled during the package installation only.

## Requirements

none

## Supported platforms

| OS | Versions |
|----|----------|
| Ubuntu | jammy, noble, resolute |
| Debian | bullseye, bookworm, trixie |
| Rocky | 8, 9, 10 |
| OracleLinux | 8, 9, 10 |
| RedHat | 8, 9, 10 |

## Benchmark

Mean time spent in the role during its CI tests, in a container. The second run has nothing to change.

| Distribution | First run | Second run | Tests |
|--------------|----------:|-----------:|------:|
| debian11 | 50.9 s | 37.0 s | 1 |
| debian12 | 51.8 s | 37.6 s | 1 |
| debian13 | 63.2 s | 42.5 s | 1 |
| oraclelinux10 | 21.1 s | 8.1 s | 1 |
| oraclelinux8 | 117.1 s | 31.4 s | 1 |
| oraclelinux9 | 113.0 s | 25.4 s | 1 |
| redhat10 | 22.5 s | 8.9 s | 1 |
| redhat8 | 86.9 s | 20.4 s | 1 |
| redhat9 | 81.0 s | 13.3 s | 1 |
| rocky10 | 23.8 s | 7.0 s | 1 |
| rocky8 | 87.1 s | 23.5 s | 1 |
| rocky9 | 124.7 s | 18.7 s | 1 |
| ubuntu22 | 79.1 s | 46.3 s | 1 |
| ubuntu24 | 72.5 s | 42.4 s | 1 |
| ubuntu26 | 68.4 s | 27.7 s | 1 |
| **Mean** | **70.9 s** | **26.0 s** | 15 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

### Source of the files

| Variable | Default | Description |
|----------|---------|--------------|
| `wazuh_repository_url` | official URL | Repository of the packages. |
| `wazuh_repository_key_url` | official URL | Key of the repository. |

### Deploy / enrollment

| Variable | Default | Description |
|----------|---------|--------------|
| `wazuh_version` | `4.x` | Version of the repository (`4.x`), part of its URL. The latest agent of this repository is installed. |
| `wazuh_manager_ip` | `1.2.3.4` | Address or name of the Wazuh manager. |
| `wazuh_repository` | undefined | Debian family only: full apt line replacing the official repository (its key is then not installed). Empty string: the repository is not managed. |
| `wazuh_manager_port` | `1514` | TCP/UDP port of the Wazuh manager's event-collection service (WAZUH_MANAGER_PORT). |
| `wazuh_manager_protocol` | `tcp` | Transport protocol used to reach the Wazuh manager (WAZUH_PROTOCOL). |
| `wazuh_registration_server` | `{{ wazuh_manager_ip }}` | Host used for the agent's initial registration/enrollment step (WAZUH_REGISTRATION_SERVER) — defaults to the same host as the manager but can be pointed at a dedicated registration service. |
| `wazuh_registration_port` | `1515` | Port of the registration/enrollment service (WAZUH_REGISTRATION_PORT). |
| `wazuh_registration_password` | `""` | Enrollment password, written by the package to /var/ossec/etc/authd.pass. Empty: enrollment without password. |
| `wazuh_keep_alive_interval` | `10` | Seconds between agent keep-alive messages to the manager (WAZUH_KEEP_ALIVE_INTERVAL). |
| `wazuh_time_reconnect` | `60` | Seconds the agent waits before attempting to reconnect to the manager after a connection loss (WAZUH_TIME_RECONNECT). |
| `wazuh_registration_ca_path / _certificate_path / _key_path` | `""` | Paths to CA certificate / client certificate / client key used for certificate-based agent registration (WAZUH_REGISTRATION_CA / _CERTIFICATE / _KEY) — empty by default (password-based or open enrollment instead). |
| `wazuh_agent_name` | `{{ ansible_facts.hostname }}` | Name of the agent on the manager. |
| `wazuh_agent_group` | `default` | Wazuh agent group assigned at registration (WAZUH_AGENT_GROUP), controlling which shared agent configuration is applied. |
| `wazuh_enrollment_delay` | `20` | Seconds the installer waits before attempting enrollment (ENROLLMENT_DELAY) — gives the manager/network time to become reachable. |

### Force reinstall

| Variable | Default | Description |
|----------|---------|--------------|
| `wazuh_agent_reinstall` | `false` | Remove the package and /var/ossec (keys included), then install again. To use for one run only: every run reinstalls and enrolls again. |
| `wazuh_agent_dl_only` | `false` | Only add the repository and download the package to the apt/dnf cache. |

Internal variable (`vars/main.yml`): `__wazuh_agent_environment`, the deployment variables read by the package scripts.

### Notes

> Every `wazuh_manager_*`, `wazuh_registration_*`, `wazuh_agent_name`, `wazuh_agent_group`, keep-alive and delay variable is **only used when the package is installed**: changing it later has no effect on an installed agent, unless `wazuh_agent_reinstall` is used.
>
> An installed agent is not upgraded by the role, but the repository stays enabled: a system upgrade can upgrade the agent. The manager must always have a version equal to or higher than its agents.
>
> The enrollment password is given in the environment of the package manager: it is displayed by Ansible with `-vvv`. Store it in a vault.
>
> Windows is not supported by this role.
>

## Generated files layout

```text
/etc/apt/keyrings/wazuh.asc                                           (Debian family, official repository)
/etc/apt/sources.list.d/wazuh.list or /etc/yum.repos.d/wazuh.repo
/var/ossec                                                            (by the package)
/var/cache/ansible/<role_name>                                        (success run flag, when success_run_flag is true)

```

## Tags

| Tag | Scope |
|-----|-------|
| `always` | Entire role — no granular tags defined in this role. |

## Examples

Default behavior: install and enroll the agent against a manager at a fixed IP, relying on the manager's own authd policy for open enrollment (no registration password).

```yaml
---
- hosts: apps_wazuh_agent
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_wazuh_agent # or lotusnoir.base.apps_wazuh_agent
  vars:
    wazuh_manager_ip: "10.0.0.10"
```

Enroll the agent with a shared registration password and assign it to a specific agent group for shared configuration.

```yaml
---
- hosts: apps_wazuh_agent
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_wazuh_agent # or lotusnoir.base.apps_wazuh_agent
  vars:
    wazuh_manager_ip: "10.0.0.10"
    wazuh_registration_password: "{{ vault_wazuh_registration_password }}"
    wazuh_agent_group: "linux-servers"
```

Force a clean reinstall of the Wazuh agent on Linux targets, purging any previous install and its state directory first.

```yaml
---
- hosts: apps_wazuh_agent
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_wazuh_agent # or lotusnoir.base.apps_wazuh_agent
  vars:
    wazuh_agent_reinstall: true
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
