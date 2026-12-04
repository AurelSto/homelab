# System Maintenance

## Update policy

The reference host runs Ubuntu 26.04.1 LTS with Ubuntu Pro enabled for ESM Apps and ESM Infrastructure.

Security updates are handled through unattended upgrades. Other package updates are reviewed and applied manually.

Livepatch is not enabled. Reboots are performed when required rather than automatically after every update.

## Package maintenance procedure

Review available updates:

~~~bash
sudo apt update
apt list --upgradable
~~~

Simulate the upgrade:

~~~bash
apt-get -s upgrade
~~~

Review package changes, dependencies, removals and potential service interruptions before proceeding.

Apply approved updates:

~~~bash
sudo apt-get upgrade
~~~

To exclude specific packages, explicitly select the packages to upgrade using `apt-get install --only-upgrade`.

Avoid unnecessary package removal, permanent package holds and configuration changes.

For significant or disruptive upgrades, assess backup readiness and recovery requirements beforehand.

## Post-maintenance verification

~~~bash
dpkg --audit
apt-get check
apt list --upgradable
systemctl is-active ssh tailscaled docker ollama
systemctl --failed --no-pager
docker ps --format 'table {{.Names}}\t{{.Status}}'
~~~

Verify that:

- Package installation completed without errors.
- Remaining updates match intentional exclusions.
- Essential services are active.
- All expected containers are running.
- Configured container health checks pass.

After network-related updates, verify remote connectivity through a fresh SSH connection over Tailscale.

Check whether Ubuntu requests a reboot:

~~~bash
if [ -f /var/run/reboot-required ]; then
    cat /var/run/reboot-required
else
    echo "No reboot required marker present"
fi
~~~

If a reboot is required, schedule it appropriately and repeat the essential availability checks afterward.

## Maintenance history

The December 2026 maintenance activities included Ubuntu Pro activation, operating system package upgrades and post-maintenance infrastructure verification.

On 2026-12-04, 18 packages were upgraded and two dependencies installed. VS Code was intentionally excluded. Tailscale was upgraded to 1.106.4.

All four essential services and 14 containers remained operational. Eight container health checks passed, remote SSH connectivity was confirmed and no reboot requirement marker was present.

## Test traceability

- [HL-05: Security update coverage](https://github.com/AurelSto/homelab/issues/7)
- [HL-06: Package upgrade integrity](https://github.com/AurelSto/homelab/issues/8)
- [HL-07: Post-maintenance availability](https://github.com/AurelSto/homelab/issues/9)
- [EX-HL-04: Historical maintenance execution](https://github.com/AurelSto/homelab/issues/22)

Service status and container health checks do not replace comprehensive application-level regression testing.

## Related documentation

- [Architecture](../../ARCHITECTURE.md)
- [Security Policy](../../SECURITY.md)
- [Network Security](../security/network-security.md)
