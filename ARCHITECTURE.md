# Architecture Overview

## System topology

~~~mermaid
graph TD
    Internet --> CF[Cloudflare Edge]
    CF --> Tunnel[Cloudflare Tunnel]

    subgraph Host["Ubuntu Host"]
        subgraph WebNet["Docker web_net"]
            Tunnel --> Caddy
            Caddy --> Nginx
        end

        subgraph Private["Private Docker Services"]
            Immich
            Paperless
            Stirling[Stirling-PDF]
            AnythingLLM
            Portainer
            Kuma[Uptime Kuma]
        end

        Ollama["Native Ollama :11434"]
        SSH["OpenSSH :22"]
        AnythingLLM --> Ollama
    end

    Client[Authorized Tailnet Client] --> Private
    Client --> SSH
~~~

The public website uses an outbound Cloudflare Tunnel. TLS terminates at Cloudflare, while Caddy forwards HTTP traffic to Nginx over the dedicated Docker network.

Private applications are accessed through Tailscale.

## Remote power management

The router and smart plug remain available while the server is off. Dynamic DNS provides the address of the router's WireGuard endpoint. The phone uses this tunnel to reach the plug's authenticated local web interface. The router reserves the plug's LAN address through DHCP. Shelly Cloud is disabled.

~~~mermaid
flowchart TD
    Phone[Android phone] -->|WireGuard via DDNS| Router[TP-Link Archer BE230]
    Router -->|Authenticated local access| Shelly[Shelly Plug S Gen3]
    Shelly -->|AC power restored| HP[HP ProDesk 400 G6 SFF]
    HP --> BIOS[Automatic BIOS power-on]
    BIOS --> Ubuntu[Ubuntu starts]
    Ubuntu --> TS[Tailscale connects]
    Phone -->|Tailscale and SSH after boot| Ubuntu
~~~

The phone routes the home LAN subnet through WireGuard. This route covers more than the plug. The plug still requires its own credentials. Remote startup depends on internet access at home, a reachable router and a working Wi-Fi connection to the plug.

**Power safety:** Shut down Ubuntu cleanly and confirm the host is fully off before switching off the plug. A lost SSH session or a failed ping alone cannot confirm shutdown. Leave power connected if the host is suspended or its state is uncertain.

Restoring power starts the host because the BIOS setting **After Power Loss** is set to **Power On**. Once Ubuntu starts, the phone switches from WireGuard to Tailscale for SSH administration through Termux.

## Host

| Component | Configuration |
|---|---|
| Hardware | HP ProDesk 400 G6 SFF |
| CPU | Intel Core i5-9500 |
| RAM | 32 GB DDR4 |
| GPU | Integrated Intel UHD 630; NVIDIA T1000 8 GB temporarily removed |
| Operating system | Ubuntu 26.04.1 LTS |
| System drive | 256 GB NVMe, ext4 |
| Data drive | 500 GB HDD, ext4 |
| Swap | 4 GiB |
| External backup | 1 TB USB drive, encrypted Restic repository |

The server operates on demand rather than continuously.

On 2026-12-28, the NVIDIA T1000 was detected by `nvidia-smi` with 8192 MiB VRAM and driver version 620.73.04. Ollama recognized it as a CUDA device. The card has since been temporarily removed. GPU inference requires revalidation after reinstallation.

See [System Maintenance](docs/operations/maintenance.md) and [Backup and Recovery](docs/operations/backup-recovery.md).

### Data drive

The persistent data drive is configured in `/etc/fstab`:

~~~fstab
UUID=<data-uuid> /home/frodo/hdd ext4 defaults,nofail 0 2
~~~

The mount point is immutable while unmounted, preventing applications from silently writing to the system drive when the data drive is unavailable.

Immich and Paperless application data reside on the data drive. Immich's PostgreSQL data resides on the system drive.

Use absolute persistent storage paths in Compose configurations. Avoid desktop-managed mount paths under `/run/media/`.

Immich requires its `.immich` storage marker files.

## Network and exposure

| Service | Binding | Intended access |
|---|---|---|
| OpenSSH | `*:22` | Authorized Tailnet client |
| Immich | `<tailscale-ip>:2283` | Tailnet |
| AnythingLLM | `<tailscale-ip>:3001` | Tailnet |
| Uptime Kuma | `<tailscale-ip>:3002` | Tailnet |
| Paperless-ngx | `<tailscale-ip>:8010` | Tailnet |
| Stirling-PDF | `<tailscale-ip>:8080` | Tailnet |
| Portainer | `<tailscale-ip>:9443` | Tailnet |
| Ollama | `*:11434` | Local clients and permitted Docker subnet |
| Caddy and Nginx | No published ports | Internal web network |
| cloudflared | No published ports | Outbound tunnel |

Supporting database, cache and machine-learning containers publish no host ports.

GNOME Remote Desktop is disabled.

UFW, Tailnet access policies and Docker port bindings provide layered network restrictions. See [Network Security](docs/security/network-security.md) for configuration details, validation results and limitations.

### SSH hardening

`/etc/ssh/sshd_config.d/10-hardening.conf`:

~~~text
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
AllowUsers frodo
MaxAuthTries 3
~~~

Remote administration uses standard OpenSSH over Tailscale.

## Deployment

Application stacks use Docker Compose.

The live website stack is managed through a separate Compose copy in Portainer's data directory. The repository contains its reference configuration.

Keep the reference and live configurations synchronized. Tunnel credentials remain outside Git.

Docker startup depends on the availability of the Tailscale address. See [systemd configuration](systemd/README.md).

## Verification

After relevant infrastructure changes, inspect service availability, network bindings and persistent storage:

~~~bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
sudo ss -tlnp
sudo ufw status numbered
sudo sshd -T | grep -E '^(passwordauthentication|permitrootlogin|allowusers|maxauthtries) '
findmnt /home/frodo/hdd
curl -sI "https://<public-hostname>" | head -1
~~~

Replace `<public-hostname>` with the configured website hostname before running the final command.

Compare results with the intended configuration. Verify authorized remote connectivity separately when network-related components change.

These checks do not establish comprehensive network isolation or application functionality.

See [Security Validation](docs/security/security-validation.md) for the assessment methodology.

## Related documentation

- [Security Policy](SECURITY.md)
- [Network Security](docs/security/network-security.md)
- [System Maintenance](docs/operations/maintenance.md)
- [Backup and Recovery](docs/operations/backup-recovery.md)
- [Shared AI services](https://github.com/AurelSto/local-ai)
- [AI development environment](https://github.com/AurelSto/local-ai-dev)
