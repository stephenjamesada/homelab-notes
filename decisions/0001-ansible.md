# ADR-0001: Ansible

Date: 2026-12-02 | Status: Proposed

## Context

Manual VM configuration is repetitive, making homelab infrastructure difficult to reproduce consistently.

## Decision

Adopt Ansible to use for configuration management and automated provisioning of Linux VMs.

## Alternatives

- Manual config: Simple, yet difficult to maintain and reproduce at an efficient speed
- Puppet: Powerful, but too complex for the needs of my lab
- Chef: Too much overhead for the proposed use case

## Consequences

- Consistent VM configs
- Repeatable deployments via playbooks
- Infra config can be tracked via Git
- Requires playbook and inventory maintenance

## References

- [Ansible Documentation](https://docs.ansible.com/projects/ansible/latest/index.html)
