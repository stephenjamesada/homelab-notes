# ADR-0007: Tailscale

Date: 2026-12-22 | Status: Accepted

## Context

I needed a way for all of my physical devices to access my
self-hosted services on the homelab without having them on the
internet, keeping everything inside my own network.

## Decision

I chose Tailscale because of its ease of use and how much control
it gives you over your own tailnet, despite how easy it is to use.
My tailnet is comprised of my desktop, laptop, phone, homelab host
(which is what the tailnet is hosted on), and all of my virtual
machines.

## Alternatives Considered

- Bare metal WireGuard: I wanted to get the hang of WireGuard conceptually, so I used Tailscale to learn it,
but it ended up being too important to the lab very quickly, so I didn't bother switching.

## Consequences

- Centralized service access between nodes
- ACLs for fine-grained access
