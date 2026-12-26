# Security Policy

## Scope and threat model

The homelab is a personal, self-hosted infrastructure environment. The static website is the only intentionally public service. Private applications and administration are restricted to authorized access paths.

Protection against a fully compromised host or authorized client is outside the current threat model.

This policy also applies to the associated local AI and development repositories.

## Network security

- Public website access uses an outbound Cloudflare Tunnel without published website container ports.
- Private application ports bind to the host's Tailscale address.
- Restricted Tailnet policies permit only required remote services.
- Administrative accounts use two-factor authentication and new devices require approval.
- Remote administration uses key-based OpenSSH with root and password authentication disabled.
- Remote desktop is disabled.
- UFW uses default deny incoming and routed policies.

Docker and Tailscale manage additional firewall rules. Published port bindings alone do not establish comprehensive network isolation.

See [Network Security](docs/security/network-security.md) for implemented controls, assessment results and accepted residual risks.

## Host and storage security

Ubuntu security updates are handled through unattended upgrades, including applicable ESM coverage. Other updates are reviewed and applied manually.

Persistent storage uses protected mount points to prevent unintended writes to the system drive when the data drive is unavailable.

Application containers use unprivileged users where configured.

Secrets remain in protected local configuration files outside Git.

Encrypted Restic backups are performed manually, with the external drive disconnected between backup sessions.

See [System Maintenance](docs/operations/maintenance.md) and [Backup and Recovery](docs/operations/backup-recovery.md).

## Vulnerability management

Container images are assessed using Trivy.

~~~bash
trivy image --severity HIGH,CRITICAL --ignore-unfixed "<image>"
~~~

Replace `<image>` with the intended image reference.

This command reports HIGH and CRITICAL findings with available fixes. Excluded and unfixed vulnerabilities remain relevant to the overall risk assessment.

Historical scanning identified outstanding vulnerabilities in AnythingLLM, Paperless, Immich and supporting images.

Review findings, update availability, compatibility and recovery requirements before changing deployed images.

Image digest pinning is preferred where practical. Live deployment references must be reconciled with repository configurations.

## Repository security

The following controls apply across the infrastructure and development repositories:

| Control | Guidance |
|---|---|
| Protected credential storage | [Git Credential Management](docs/security/git-credential-management.md) |
| Publication identity and historical metadata | [Git Privacy](docs/security/git-privacy.md) |
| Secret detection and publication checks | [Secret Scanning](docs/security/secret-scanning.md) |
| Validation, evidence and risk acceptance | [Security Validation](docs/security/security-validation.md) |

Keep credentials, tokens, private keys, runtime data and private audit evidence outside public repositories.

Review publication candidates and reachable history before publishing. Investigate scanner findings and coverage discrepancies.

History rewriting requires explicit authorization and recovery preparation.

## Known limitations

- Portainer has Docker socket access, equivalent to highly privileged host access.
- AnythingLLM retains the SYS_ADMIN capability.
- Stirling-PDF relies on network restrictions rather than built-in application authentication.
- Ollama listens on all interfaces without built-in API authentication.
- Docker cross-network isolation has not been comprehensively validated.
- Some container images are not pinned by digest.
- The public website has no Cloudflare Access policy.
- External notification topics must remain private.
- Credential retrieval and recent security changes require post-reboot validation.
- Automated secret scanning is implemented across the three engineering repositories. Local hooks are bypassable, and CI scanning does not prevent initial publication.
- Full database restoration and disaster recovery remain untested.

Accepted risks must be reassessed when deployment configuration, dependencies or threat assumptions change.

## Incident history

- November 2026: A published Cloudflare tunnel token was rotated and removed from Git history. Previously exposed Paperless credentials were regenerated.
- November 2026: Six private containers failed to start correctly because Docker started before the Tailscale address became available. The containers were recreated and startup ordering was corrected. Independent external monitoring remains pending. See [incident record](https://github.com/AurelSto/homelab/issues/1) and [systemd configuration](systemd/README.md).

## Reporting vulnerabilities

Use GitHub private vulnerability reporting where available. Otherwise, request a private reporting channel without publishing sensitive details.

## Related resources

- [Architecture](ARCHITECTURE.md)
- [Shared AI services](https://github.com/AurelSto/local-ai)
- [AI development environment](https://github.com/AurelSto/local-ai-dev)
- [Engineering Project](https://github.com/users/AurelSto/projects/1)
