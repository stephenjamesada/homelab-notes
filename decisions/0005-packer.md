# ADR-0005: Packer

Date: 2026-12-22 | Status: Accepted

## Context

Building my virtual machine automation stack, OpenTofu was set and works well
for my existing infrastructure, so the next step for me was to make reusable
golden images that OpenTofu can reference in the virtual machine's domain
resource block, and make new VMs much easier to spin up.

## Decision

Considering that Packer is a tool that uses HCL, I considered it the best fit
to use alongside OpenTofu for compatibility purposes, making a virtual machine
"conveyor belt" of sorts, being a new big piece in the pipeline. Packer's synergy
with cloud-init alongside provisioners make it perfect for the way I want to get my
images set up. No other alternatives considered for this reason.

## Consequences

- HCL compatibility with OpenTofu
- Much faster and easier VM building
- Makes creating unique images more intuitive
