# ADR-0006: Docker

Date: 2026-12-22 | Status: Accepted

## Context

I used Docker on my homelab before, but it was on the host.
I had difficulties rebuilding my previous services so I started
from scratch on the Debian VM that now only runs Docker.

## Decision

This decision is for separation of concerns and ensure Docker is isolated
from the host environment, making sure that the host does hypervisor/infrastructure
work only.

## Alternatives Considered

- Podman: I gave Podman a try, but I used Docker much too often to stick with Podman,
even if there are a lot of similarities as container solutions.

## Consequences

- Easy Docker Compose configurations
- More efficient host resources
- Hands-on with real Docker containers
