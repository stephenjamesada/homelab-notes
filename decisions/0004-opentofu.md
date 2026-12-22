# ADR-0004: OpenTofu

Date: 2026-12-22 | Status: Accepted

## Context

As I started to get more comfortable with automation in my homelab,
I considered using OpenTofu for provisioning the creation of new VMs,
rather than using HashiCorp's Terraform.

## Decision

I wanted to use a more "commercially flexible" and actually open-source provisioning tool like OpenTofu in my homelab.
This allows me to create new virtual machines more easily rather than using virsh to spin up a new instance by hand, as well as making my existing infrastructure easier to manage.

## Alternatives Considered

- Terraform: Similar product, so I don't think I'll consider Terraform for any reason anytime soon, other than curiosity.
- Pulumi: Enticing, but I prefer a more HCL-centered approach after getting comfortable with OpenTofu; also has a smaller provider pool than Terraform/OpenTofu.
- Crossplane: Not needed at all; I don't work with Kubernetes on my homelab.

## Consequences

- Easier to configure existing or new virtual machines
- Ability to commit .tf resource blocks alongside libvirt XMLs (as a source of truth)
- Works great with Packer
