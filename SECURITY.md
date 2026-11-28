# Security Policy

Security architecture, known limitations and reporting process for this self-hosted deployment. Last verified against the running host: 2026-11-20. See [ARCHITECTURE.md](ARCHITECTURE.md) for the full topology and verification commands.

## Scope and threat model

A single personal server on a home network. The only intentionally public service is a static portfolio site. Everything else is for private use and should be reachable only from devices on my Tailscale network. Protection against a compromised tailnet device or a compromised host is out of scope.

This repository also maintains shared Git authentication, repository privacy, secret scanning and security validation guidance for the associated infrastructure and development repositories.

## Network isolation

- **No inbound ports.** The router has no port forwards. The public site is reached through an outbound Cloudflare Tunnel (`cloudflared` → Caddy → Nginx) on a private Docker network; Caddy and Nginx publish no host ports.
- **Tailscale-bound services.** The published ports of Immich (`2283`), Paperless-ngx (`8010`), Stirling-PDF (`8080`), AnythingLLM (`3001`), Uptime Kuma (`3002`) and Portainer (`9443`) are bound to the host's Tailscale address, not to `0.0.0.0`. These bindings are intended to prevent direct access through LAN and public interfaces. Independent external reachability testing remains a separate validation requirement.
- **Host firewall (UFW).** Default deny for incoming traffic; allow on the `tailscale0` interface. Traffic to Ollama (`11434`) is permitted by the general `tailscale0` allow rule and the explicit allowance for the AnythingLLM Docker subnet.
- **Docker bypasses UFW** for published container ports, so those ports are protected by their bind address in the compose files, not by firewall rules.
- **Native services on all interfaces.** Ollama (`11434`) and the remote desktop service (`3389`) listen on all interfaces and rely on UFW; RDP is allowed only on `tailscale0`.

## Host hardening

- **SSH:** key-only authentication, no root login, `AllowUsers` restricted to one account, `MaxAuthTries 3`. Port 22 has no dedicated firewall allowance; intended remote access is through the general `tailscale0` allow rule.
- **Updates:** `unattended-upgrades` installs security updates automatically (Ubuntu security and ESM security pockets only). Other package updates are applied manually. Kernel and some library updates take effect only after a reboot.
- **Drive mount safety:** the data drive is mounted via `/etc/fstab` with `nofail`, and its mount point is immutable while unmounted (`chattr +i`), so a missing drive makes containers fail instead of silently writing to the system drive.

## Containers and storage

- **Unprivileged users where configured.** Paperless-ngx runs its application processes as UID/GID 1000 (`USERMAP_UID`/`USERMAP_GID`). Stirling-PDF's image uses UID/GID 1000 by default. Data directories on the data drive are owned by `1000:1000`.
- **Immich startup checks.** Immich verifies marker files (`.immich`) in its upload folders on startup and refuses to start if they are missing or unreadable. This catches an unmounted or replaced storage volume; it is not an integrity check of the stored files.
- **Secrets** are kept in git-ignored `.env` files; each stack documents its variables in `.env.example`. The Cloudflare tunnel token for the Portainer-managed `website-tunnel` stack lives in the environment files next to that stack's compose file on the host.

## Vulnerability scanning

Images are scanned with [Trivy](https://github.com/aquasecurity/trivy), installed from its apt repository. Counts below are HIGH and CRITICAL findings that have a fix available (`--ignore-unfixed`); findings with no fix are not actionable and are left out.

Scan one image: `trivy image --severity HIGH,CRITICAL --ignore-unfixed <image>`

Results on 2026-11-23 (fixable HIGH/CRITICAL):

| Image | Findings | Action |
| :--- | :--- | :--- |
| AnythingLLM | 933 before, 231 after | Updated to the newer build; digest pinning was recorded at the time. Current deployment pinning requires reconciliation (see known limitations). |
| Paperless-ngx 3.4.2 | 204 | None. 3.5.1 is out but still has 203. Most findings are Debian client libraries (PostgreSQL, Kerberos, MariaDB) in the base image. Recheck on the next release. |
| Uptime Kuma 2.5.12 | 76 | None. The `:2` tag is the same version with the same findings. Recheck when a new release ships. |
| Immich server / PostgreSQL / machine-learning | 137 / 143 / 19 | Not yet addressed. Needs a database backup before changing `IMMICH_VERSION`. |
| Paperless PostgreSQL | 46 | Not yet addressed. |
| Portainer, Stirling-PDF, Valkey, nginx, cloudflared, Caddy, Redis | 0 to 7 each | None. |

Published port bindings restrict intended direct access to the tailnet. These configuration controls do not establish independent verification of external reachability or isolation. The CVEs were not reviewed one by one, so this does not mean the findings are harmless.

## Shared repository security

The following policies apply to infrastructure and associated
development repositories.

### Git authentication and credential storage

Prefer protected credential storage over persistent plaintext
credential files. Review effective Git helper configuration across
all applicable scopes. The Linux reference implementation uses
Git's libsecret helper and GNOME Keyring.

See [Git Credential Management](docs/security/git-credential-management.md)
for migration, validation, recovery and maintenance procedures.

### Git identity and repository privacy

Use an appropriate publication identity and review author and
committer metadata before publication. Changes to future commit
identity do not remove historical metadata.

History rewriting requires explicit authorization, recovery
preparation and coordination. Preserve existing history where
the expected benefit does not justify the disruption.

See [Git Privacy](docs/security/git-privacy.md).

### Secret detection and publication

Keep credentials, tokens, private keys, runtime data and private
audit evidence outside public repositories. Git ignore rules
provide preventive filename-based exclusions but do not establish
that allowed files are free of sensitive content.

Review publication candidates and reachable history using a
validated scanner and manual inspection. Investigate findings,
errors and coverage discrepancies before acceptance.

See [Secret Scanning](docs/security/secret-scanning.md).

### Security validation and evidence

Distinguish configuration inspection, functional testing,
independent security testing and formal risk acceptance.

Preserve private evidence and document the scope, results and
limitations of each validation procedure. Historical acceptance
does not automatically authorize a changed publication candidate.

See [Security Validation](docs/security/security-validation.md).

Project-specific security requirements remain with the
[local AI services](https://github.com/AurelSto/local-ai) and
[AI development environment](https://github.com/AurelSto/local-ai-dev)
repositories.

## Known limitations

- **Portainer** has access to the Docker socket, which is equivalent to root on the host. Its published binding is intended for Tailnet access.
- **AnythingLLM** runs with the `SYS_ADMIN` capability.
- **Stirling-PDF** has its built-in login disabled (`DOCKER_ENABLE_SECURITY=false`); its published binding relies on Tailnet access controls rather than application login.
- **Image tags.** Pinned by digest: Paperless-ngx, Stirling-PDF, Uptime Kuma, Portainer, Valkey, and the `website-tunnel` images (nginx, cloudflared, Caddy), including the live Portainer-managed stack. The local-ai reference Compose file specifies an AnythingLLM digest, but the inspected running container was created using the latest tag. Live deployment pinning remains unverified. Tag only, not yet pinned: Immich (server, machine-learning and PostgreSQL; the first two follow `IMMICH_VERSION`) and Paperless's PostgreSQL and Redis.
- **No Cloudflare Access** policy is configured; the only public service is the static site.
- **Alerts** are delivered through the public `ntfy.sh` service. The topic name is the only secret, so alerts contain service names only.
- **No backups yet.** Data lives on single disks, and Immich's database and the Docker volumes sit on the system drive; see the roadmap in [README.md](README.md).

- **Tailnet access policies.** Independent review of ACLs or grants and permitted client identities remains pending.
- **External reachability.** Independent testing of Ollama access from unintended network locations remains pending.
- **Container isolation.** Docker network boundaries have not been independently validated against all unintended communication paths.
- **Credential persistence.** Post-reboot retrieval from the selected keyring backend remains to be verified.
- **Repository security automation.** Pre-commit and CI-based secret scanning remain planned controls.
- **Recovery assurance.** Backup integrity checks do not establish successful restoration; restoration testing remains pending.

## Incident history

- **2026-11:** A Cloudflare tunnel token was committed to this repository by mistake (in an example env file) and stayed public for several days. It was rotated in Cloudflare on 2026-11-19, replaced in the running stack, and scrubbed from the Git history. Earlier commits of the Paperless compose file also contained credentials; the database password and secret key were regenerated.
- **2026-11:** After a reboot, six containers bound to the Tailscale address (AnythingLLM, Immich, Paperless-ngx web server, Portainer, Stirling-PDF, Uptime Kuma) did not start, because `docker.service` came up before `tailscale0` had its IP (`cannot assign requested address`). Starting them by hand left them running with no network and no published ports, so they looked healthy in `docker ps` but were unreachable. The outage lasted about a day and went unnoticed, since Uptime Kuma was one of the failed containers. Found and fixed on 2026-11-22: the containers were recreated, and a systemd drop-in now makes Docker wait for the Tailscale IP at boot (see [systemd/README.md](systemd/README.md)). Still open: a heartbeat check that runs outside this server, so that an outage of the monitoring itself is reported.

## Reporting a vulnerability

This is a personal infrastructure repository. If you find a security issue or misconfiguration, use GitHub's private vulnerability reporting if enabled (Security tab → Report a vulnerability). If unavailable, request a private reporting channel without including sensitive details in a public issue.
