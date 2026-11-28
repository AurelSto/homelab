# Security Validation

## 1. Purpose and Scope

This guide defines a repeatable security validation methodology for the homelab, shared AI services and associated development repositories. It supplements the [Security Policy](../../SECURITY.md). It is not a certification or a guarantee of security. Validate the actual deployment and record the date, scope and limitations of each assessment.

## 2. Validation Principles

Separate configuration inspection, functional tests, negative tests and preservation checks. A configured restriction is not proof of enforcement. Define expected results before execution, stop on unexpected errors, and retain failed attempts rather than silently replacing them with successful runs.

Use least privilege and read-only inspection first. Obtain authorization for changes, credential operations, service interruptions and publication. Avoid printing environment variables, full container inspection output, authentication headers or credential-helper responses.

## 3. Baseline and Change Control

Record repository identities, HEAD, refs, working inventories and relevant file fingerprints before changes. Include staged and unpublished files in the scope explicitly. Record service state, container identities and relevant configuration metadata. Compare the same observations after changes.

Example read-only checks, run from the intended repository:

```bash
git rev-parse --show-toplevel
git rev-parse HEAD
git --no-optional-locks status --short --branch --untracked-files=all
git diff --cached --stat
```

These commands identify the repository, current commit, working inventory and staged change summary. Inventory equality alone does not establish file-content equality. Use checksums for explicitly selected files and protect the resulting evidence.

## 4. Host and Network Validation

Inspect listening sockets, firewall policy, service status and published container bindings. Compare the observations with the intended topology in [Architecture](../../ARCHITECTURE.md).

```bash
sudo ss -ltnp
sudo ufw status verbose
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
systemctl is-active ollama
```

These commands inspect TCP listeners, firewall rules, running containers and Ollama service state. Their output can contain infrastructure identifiers; retain it privately.

Test reachability separately from authorized and unauthorized network locations, including applicable LAN, tailnet and external paths. Test IPv4 and IPv6 where applicable. Review tailnet ACLs or grants, Docker firewall interactions and inter-container paths. A local listener or firewall listing does not prove external isolation. Do not broaden firewall rules merely to make a test succeed.

## 5. Container and Storage Validation

Review image references, published bindings, network membership, capabilities, privileged mode, socket mounts and persistent storage. Inspect only necessary fields to avoid exposing environment secrets. Treat Docker socket access as highly privileged. A running or healthy container does not establish correct access control or application availability.

Use vulnerability scanning separately from secret scanning. Record image digest, scanner version, database freshness, filters and finding disposition. Unfixed or filtered vulnerabilities remain outside the reported count. Verify backups and restoration independently; a checksum-valid archive is not a tested restore.

## 6. AI Services and Development Clients

Verify local model endpoints, configured providers, model storage and intended network paths. Check cloud features, telemetry preferences, workspace trust and sensitive-file exclusions. Local inference does not establish absence of all outbound traffic. Review generated code before execution and never grant unnecessary privileges to an AI client.

Service-specific guidance belongs in [local-ai](https://github.com/AurelSto/local-ai); IDE configuration and development workflows belong in [local-ai-dev](https://github.com/AurelSto/local-ai-dev). Avoid duplicating those configurations here.

## 7. Git Authentication and Privacy

Review effective credential helper configuration in every relevant repository context. Validate synthetic storage, retrieval and cleanup before real credential migration. Compare real credentials only in protected process memory; never print them. Verify desktop and SSH behavior separately and distinguish same-user access from isolation.

Authenticated read-only requests do not prove token-specific write authorization. Validate publication separately with explicit approval. Reboot persistence and recovery require their own tests. See [Git Credential Management](git-credential-management.md) and [Git Privacy](git-privacy.md).

## 8. Secret Scanning and Coverage

Use [Secret Scanning](secret-scanning.md) for scanner setup, synthetic validation, reachable history, independent snapshots and unpublished file review. Record scope, versions, rules, exit codes, findings, warnings, errors and exclusions. Reconcile scanner-reported coverage with the intended inventory; investigate discrepancies rather than treating a zero finding count as sufficient.

Review the exact publication candidate, including staged bytes. Repeat scanning after content changes. Keep raw reports and historical sensitive material outside public repositories.

## 9. Evidence and Assertion Accounting

Use a private workspace owned by the assessing account, with restrictive directory and file permissions. Record checksums of selected evidence and protect manifests alongside their payloads. Avoid copying ignored data or credentials unless necessary and explicitly authorized. Define retention and recovery arrangements.

Record each assertion's purpose, expected result, actual result and status. Distinguish passed, failed, deferred, not applicable and accepted residual risk. Count repeated assertion executions accurately; do not represent them as independent security controls. Preserve failed runs and explain corrective actions. Checksums establish consistency with recorded bytes, not independent authenticity or comprehensive coverage.

## 10. Finding Classification and Risk Acceptance

Investigate findings in private. Distinguish confirmed exposures, heuristic false positives, unresolved findings and accepted residual risks. Rotate or revoke exposed active credentials as appropriate; history rewriting alone does not revoke them.

A risk acceptance record should include scope, evidence references, impact, likelihood, residual risk, rationale, owner approval and reassessment triggers. Do not classify a true positive as a false positive merely because its residual risk is accepted. Keep sensitive details private and publish only sanitized summaries.

## 11. Reference Validation Results

The reference assessment covered five repositories and 56 reachable commits, including supplemental snapshot verification where scanner counts differed. It recorded one accepted historical true positive, no confirmed active exposures and no unresolved detected findings within the tested scope. Two heuristic false positives were classified. These observations do not establish exhaustive detection.

The credential migration recorded 868 successful assertion executions across 18 successful suites. The broader private acceptance process recorded 1,282 successful assertion executions in total, including repeated preservation checks. These totals are not independent security controls and should not be added together. Failed historical attempts were retained; the broader total excludes the original scanner validation and failed attempts.

The private audit was accepted with documented limitations. That acceptance did not authorize publication or establish current publication readiness. No private audit records are distributed with this guide.

## 12. Deferred and Unverified Controls

| Control | Reference status |
|---|---|
| Tailnet ACLs or grants | Independent review deferred |
| External Ollama reachability | Independent negative testing deferred |
| Docker isolation | Comprehensive validation deferred |
| Credential retrieval after reboot | Deferred |
| Actual push authorization | Separate publication gate |
| Same-user session isolation | Not established |
| Token scope, expiry and rotation recovery | Not comprehensively verified |
| Backup restoration | Not tested |
| Forensic erasure and external historical copies | Not established |
| Automated secret scanning | Future control |
| Historical working-file hashes | Not independently revalidated against current bytes |
| Nested evidence integrity and exhaustive secret detection | Not established |

Reassess these limitations when deployment, dependencies, access policies or threat assumptions change.

## 13. Publication Acceptance Gate

Before committing or pushing, confirm repository ownership and destination, review the complete candidate, reconcile intended file inventory, verify documentation links and exclude private evidence. Check effective Git identity without exposing personal metadata in shared logs. Scan the exact candidate and investigate findings and errors. Verify staged content against the reviewed candidate, repeat checks if it changes, and obtain explicit authorization.

After an authorized push, verify remote commit identity and intended file availability. Do not treat a successful push as proof that the repository is free of secrets. Record sanitized acceptance results and outstanding limitations separately from private evidence.

## 14. Related Documentation

- [Security Policy](../../SECURITY.md)
- [Architecture](../../ARCHITECTURE.md)
- [Git Credential Management](git-credential-management.md)
- [Git Privacy](git-privacy.md)
- [Secret Scanning](secret-scanning.md)

