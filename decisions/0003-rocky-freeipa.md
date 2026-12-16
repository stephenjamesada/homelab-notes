# ADR-0003: Rocky Linux 10 + FreeIPA

Date: 2026-12-16 | Status: Accepted

## Context

The license to use Windows Server 2022 for free was running out,
and I needed a free identity alternative, as I had previously used
Windows Server only for Active Directory and Domain Controller purposes.
At the time, I had a single Windows 11 VM set up alongside it, and was connected
to that Window Server domain, but due to tight resources, I had to destroy that
Windows 11 machine, as I wasn't using it for much other than for fixing and breaking.

## Decision

Choosing Rocky Linux 10 configured with FreeIPA to replace Windows Server 2022 entirely in
the homelab setup, and to connect all virtual machines to the domain, for centralized access.

## Alternatives Considered

- Kanidm: Easier and lighter identity solution compared to FreeIPA. Not chosen due to sufficient
resources to maintain a decently sized (regarding virtual storage and memory) Rocky VM.
- LLDAP: Smaller Web UI LDAP server. Not chosen for similar reasons in comparison to Kanidm.
- 389, OpenLDAP: Generic LDAP servers; not chosen due to the customization factor being too high
for my liking (e.g., configuring your own Kerberos, OIDC, management, etc.)

## Consequences

- Greater Linux support
- Ease of access and connection for Linux/Unix systems in comparison to traditional Active Directory
- Versatile toolset to build skills with essential tools, yet not overwhelming
- Familiarity with RHEL systems (Rocky)
