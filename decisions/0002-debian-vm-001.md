# ADR-0002: Remove OPNsense as Debian VM's Exit Node

Date: 2026-12-04 | Status: Accepted

## Context

All nodes in the homelab's tailnet, including virtual machines, have OPNsense as their exit node.
I found out today, after supposed "difficulty" of figuring out networking issues from the Debian VM
used for Docker (unable to reach containers from physical nodes), it was as simple as removing OPNsense
as Debian's exit node, and the service I was trying to access (Gitea) was functional.

## Decision

The Debian virtual machine used for Docker services on the homelab will have no exit node,
being the only node in the tailnet with no exit node.

## Consequences

- Less networking overhead
- Docker now reachable
