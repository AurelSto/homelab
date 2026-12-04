# Network Security

## Overview

The homelab uses Cloudflare Tunnel for public website access, Tailscale for private remote access and Docker bridge networks for internal application communication.

This document consolidates SEC-01 (Tailnet security), SEC-02 (Ollama exposure) and SEC-03 (Docker isolation).

See [Architecture](../../ARCHITECTURE.md) for topology and service bindings.

## Tailnet access control

Administrative accounts use two-factor authentication, and new Tailnet devices require manual approval. Recovery codes are stored separately from the server.

The restricted Tailnet policy permits the authorized remote client to access only the following services:

| Service | TCP port |
|---|---:|
| OpenSSH | 22 |
| Immich | 2283 |
| AnythingLLM | 3001 |
| Uptime Kuma | 3002 |
| Paperless-ngx | 8010 |
| Stirling-PDF | 8080 |
| Portainer | 9443 |

Direct remote Ollama access and reverse connections to the remote client are not granted.

Remote administration uses key-based OpenSSH. Tailscale SSH policy rules were removed, GNOME Remote Desktop was disabled and its dedicated firewall rules were removed. The RDP package remains installed but inactive.

## Firewall and Ollama

UFW uses default deny incoming, allow outgoing and deny routed policies.

The general `tailscale0` allowance remains configured, with fine-grained remote authorization provided by the Tailnet policy.

An explicit Docker subnet allowance permits AnythingLLM to access Ollama on TCP port 11434.

Ollama listens on all interfaces and does not provide API authentication by default. Access restrictions depend on the effective firewall and network policies.

Selected external IPv4 and unauthorized Tailnet connection attempts to Ollama timed out.

See [local-ai](https://github.com/AurelSto/local-ai) for service configuration.

## Docker isolation

Private application ports bind to the host's Tailscale IPv4 address. Supporting database and cache containers publish no host ports.

The public website uses a dedicated Docker bridge network without published host ports.

Docker-managed forwarding rules can bypass ordinary UFW filtering. Binding ports to the Tailscale address restricts the destination but does not independently establish the originating network interface.

Potential cross-network communication through published ports was identified but not independently tested. The residual risk was accepted without additional firewall changes.

## Validation

| Execution | Result |
|---|---|
| [EX-HL-01: Tailnet security](https://github.com/AurelSto/homelab/issues/19) | Pass with Warning |
| [EX-HL-02: External Ollama exposure](https://github.com/AurelSto/homelab/issues/20) | Pass with Warning |
| [EX-HL-03: Docker isolation](https://github.com/AurelSto/homelab/issues/21) | Partial |

These historical executions contain related Test Cases, results and limitations. Evidence confidence is classified as Reported.

Raw security evidence remains private.

## Remaining limitations

- Comprehensive LAN, IPv6 and alternative ingress testing remains incomplete.
- Docker cross-network isolation is not fully established.
- Reverse Tailnet connectivity restrictions have not been independently tested.
- New device enrollment and account recovery remain untested.
- Security configuration persistence after reboot requires validation.

The existing controls do not establish universal network isolation.

## Maintenance

Reassess access restrictions after changes to devices, Tailnet policies, published ports, Docker subnets, firewall rules or public ingress.

Verify authorized connectivity and relevant denied paths after changes. Preserve administrative access and obtain approval before disruptive modifications.

## Related documentation

- [Security Policy](../../SECURITY.md)
- [Security Validation](security-validation.md)
- [Architecture](../../ARCHITECTURE.md)
- [Engineering Project](https://github.com/users/AurelSto/projects/1)
