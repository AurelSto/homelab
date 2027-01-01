# homelab

Self-hosted infrastructure running on an HP ProDesk 400 G6 SFF with an Intel Core i5-9500, 32 GB RAM, Ubuntu 26.04.1 LTS and Docker Compose.

The server provides private application hosting, local AI services and a public static website.

## Technology stack

| Component | Technology |
|---|---|
| Infrastructure | Ubuntu, Docker Compose, Portainer |
| Storage | 256 GB NVMe, 500 GB HDD |
| Remote access | Tailscale, OpenSSH |
| Public ingress | Cloudflare Tunnel, Caddy, Nginx |
| Backup | Restic, external 1 TB drive |
| Monitoring | Uptime Kuma |

## Repository structure

~~~text
homelab/
├── stacks/
│   ├── immich/
│   ├── paperless/
│   ├── portainer/
│   ├── stirling-pdf/
│   ├── uptime-kuma/
│   └── website-tunnel/
├── systemd/
├── docs/
│   ├── security/
│   └── operations/
└── .github/ISSUE_TEMPLATE/
~~~

## Documentation

| Document | Scope |
|---|---|
| [Architecture](ARCHITECTURE.md) | Topology, hardware, services and ports |
| [Security Policy](SECURITY.md) | Security controls and known risks |
| [Network Security](docs/security/network-security.md) | Tailnet, firewall and Docker isolation |
| [System Maintenance](docs/operations/maintenance.md) | Ubuntu updates and maintenance |
| [Backup and Recovery](docs/operations/backup-recovery.md) | Encrypted backups and recovery |
| [Systemd Configuration](systemd/README.md) | Service startup dependencies |

Shared repository security procedures are maintained under [docs/security](docs/security/).

## Deployment

### Prerequisites

~~~bash
sudo apt update
sudo apt install git docker.io docker-compose-v2
sudo usermod -aG docker "$USER"
~~~

Docker group membership grants root-equivalent privileges. Apply it only to trusted administrative accounts and start a new login session afterward.

### Host preparation

1. Install Tailscale, authorize the device and configure restricted access policies.
2. Prepare persistent storage using the mount configuration in [Architecture](ARCHITECTURE.md). Preserve existing data when reusing a drive.
3. Create the required application data directories with appropriate ownership.
4. Create the required external Docker volumes:

   ~~~bash
   docker volume create portainer_data
   docker volume create anythingllm_storage
   ~~~

5. Configure [Docker startup dependencies](systemd/README.md).
6. Configure SSH hardening and [network security](docs/security/network-security.md). Preserve administrative access while changing firewall rules.
7. Prepare application configuration and private environment files before deploying the Compose stacks.
8. Configure encrypted backups and verify service availability.

For recovery of an existing deployment, follow [Backup and Recovery](docs/operations/backup-recovery.md).

## Engineering and quality management

Test Cases, Test Executions and defects are maintained as GitHub issues.

The centralized engineering project manages testing, development activities, risks and future improvements.

See [repository issues](https://github.com/AurelSto/homelab/issues) and the private [Engineering Project](https://github.com/users/AurelSto/projects/1).

Remaining improvements include image pinning, independent external monitoring, storage encryption and comprehensive recovery validation.

Automated secret scanning is implemented across the three engineering repositories. See [Secret Scanning](docs/security/secret-scanning.md).

## Related repositories

- [local-ai](https://github.com/AurelSto/local-ai): Ollama, AnythingLLM and local AI services.
- [local-ai-dev](https://github.com/AurelSto/local-ai-dev): IDE integration, coding models, development automation and performance benchmarks.
