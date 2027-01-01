# Backup and Recovery

## Backup strategy

The homelab uses Restic for encrypted backups to an external 1 TB USB drive formatted with NTFS.

Backups are performed manually, approximately weekly. The external drive remains disconnected between backup sessions to reduce exposure to accidental deletion, hardware failures and compromised applications.

No automated backup schedule or snapshot deletion policy is currently configured.

## Backup scope

| Included | Excluded |
|---|---|
| Personal files and original photos | Reproducible Ollama model files |
| Infrastructure repositories and configuration | AnythingLLM workspace data |
| SSH, GPG and credential storage | Python virtual environments |
| Immich and Paperless application data | Machine-learning caches |
| PostgreSQL logical backups | Running PostgreSQL data directories |
| Portainer and Uptime Kuma data | Redis runtime data |

AnythingLLM workspace data is intentionally excluded because it is not currently required for recovery.

Review backup exclusions whenever application usage or storage requirements change.

## Configuration

| Component | Location |
|---|---|
| Backup command | `/usr/local/sbin/homelab-backup` |
| Configuration | `/etc/homelab-backup/` |
| Restic password file | `/etc/restic/homelab.password` |
| External drive mount | `/mnt/seagate-backup` |
| Execution logs | `/var/log/homelab-backup/` |
| Temporary staging | `/var/lib/homelab-backup/staging/` |

The external drive uses a non-automatic mount configuration.

The Restic repository uses encryption. Its password file is restricted to root and excluded from backups. A separate offline recovery copy of the password is retained.

Repository identifiers, storage UUIDs, credentials and private configuration values are not published.

## Weekly backup procedure

1. Connect the external backup drive.
2. Execute:

~~~bash
sudo homelab-backup
~~~

3. Review the preflight summary and confirm execution.
4. Wait for successful completion.
5. Review any reported warnings or failures.
6. Unmount the external drive:

~~~bash
sudo umount /mnt/seagate-backup
~~~

7. Disconnect the drive after successful unmounting.

Do not disconnect the drive while backup operations are running.

## Backup execution

The backup script performs the following operations:

1. Validate privileges, execution lock, storage availability, repository identity and application prerequisites.
2. Stop selected applications to reduce data inconsistency.
3. Create and validate PostgreSQL database dumps.
4. Create an application-data snapshot.
5. Restart affected applications.
6. Create a regular filesystem snapshot.
7. Check Restic repository integrity and synchronize pending writes.

Application downtime is limited by restarting services before the regular filesystem backup.

Database backups use logical PostgreSQL dumps and global object exports rather than copies of running database directories.

The script attempts to restore affected services and clean temporary staging data when execution fails.

A forced termination or power failure may require manual recovery.

## Failure handling

If a backup fails:

- Review the execution log.
- Verify that affected applications have restarted.
- Investigate the failure before repeating the backup.
- Check for incomplete staging data or snapshots.
- Do not delete existing snapshots automatically.

Portainer may return exit code 2 during shutdown. This specific condition is accepted as a warning by the backup script. Other unexpected shutdown failures must be investigated.

## Recovery

Recovery requires access to the external drive, Restic repository and offline recovery password.

For individual files, select the appropriate snapshot and restore into a separate temporary directory. Compare the restored files before replacing production data.

For database recovery, restore the logical PostgreSQL dumps into a compatible database environment. Validate database contents and application functionality before reconnecting production services.

For complete host recovery:

1. Reinstall and prepare the operating system.
2. Restore required configuration and repositories.
3. Recreate storage mounts and application dependencies.
4. Restore application data and databases.
5. Restore credentials securely.
6. Recreate services and verify functionality.

These are recovery guidelines, not a fully validated disaster recovery procedure.

## Validation

The accepted backup execution on 2026-12-02 created two encrypted snapshots containing approximately 28.9 GiB of data.

Repository integrity checks, database archive validation, selected-file restoration and service recovery completed successfully, with an accepted Portainer shutdown warning.

Earlier failed backup attempts were retained as separate execution records.

| Execution | Result |
|---|---|
| [EX-HL-05: Initial backup](https://github.com/AurelSto/homelab/issues/23) | Fail |
| [EX-HL-06: Second backup](https://github.com/AurelSto/homelab/issues/24) | Fail |
| [EX-HL-07: Corrected backup and restoration](https://github.com/AurelSto/homelab/issues/25) | Pass with Warning |

## Known limitations

- Full database restoration and disaster recovery have not been tested.
- Repository integrity checks did not include a complete read of all stored backup data.
- Independent recovery password availability was confirmed on 2026-12-26. Repository access using that copy has not been tested.
- Snapshot retention and pruning remain undefined.
- The backup drive is stored locally; off-site redundancy is not implemented.
- Manual execution depends on regular operator participation.

Reassess backup scope, storage capacity and recovery requirements when the infrastructure changes.

## Related documentation

- [Architecture](../../ARCHITECTURE.md)
- [System Maintenance](maintenance.md)
- [Security Policy](../../SECURITY.md)
