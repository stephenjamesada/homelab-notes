# PB-002: `myping.yml`

## Playbook

- [myping.yml](https://github.com/stephenjamesada/homelab-infrastructure/blob/main/ansible/playbooks/myping.yml)

---

> False if blank, true if marked

## Checklist

- [ ] Fact gathering?
- [x] All hosts?

## What does it do?

- Example task 1: Ping the hosts with ansible.builtin.ping

## Purpose

To rebuild a basic builtin Ansible function to learn more about creating playbooks.

## Notes

I noticed that after testing both my playbook and `ansible all -m ansible.builtin.ping`, it seemed as if my playbook was slightly faster.
Is it because my playbook doesn't gather facts?
