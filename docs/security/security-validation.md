# Security Validation

## Principles

Validate actual deployments rather than configuration intent alone.

Separate configuration inspection, functional tests, negative tests and preservation checks. Define expected results before execution and retain failed attempts.

Use read-only inspection first. Obtain authorization for changes, service interruptions, credential operations and publication.

## Validation scope

| Area | Validation guidance |
|---|---|
| Host and network | [Network Security](network-security.md) |
| System maintenance | [Maintenance](../operations/maintenance.md) |
| Storage and recovery | [Backup and Recovery](../operations/backup-recovery.md) |
| Git authentication | [Git Credential Management](git-credential-management.md) |
| Git metadata | [Git Privacy](git-privacy.md) |
| Repository scanning | [Secret Scanning](secret-scanning.md) |
| AI services | [local-ai](https://github.com/AurelSto/local-ai) |
| Development clients | [local-ai-dev](https://github.com/AurelSto/local-ai-dev) |

Review container privileges, capabilities, socket mounts, image references and persistent storage.

Record vulnerability scanner versions, database freshness, filters and finding dispositions.

Local inference does not establish absence of outbound traffic. Review AI client permissions, cloud features and sensitive-file exclusions.

## Evidence management

Record baseline repository identities, refs, working inventories, relevant fingerprints and service states. Compare equivalent observations after changes.

For each execution, record:

- Test Case and execution identifiers.
- Environment, date, scope and method.
- Expected and actual results.
- Outcome, evidence confidence and limitations.
- Findings, corrective actions and remaining risks.

Protect raw evidence with restrictive permissions. Never publish credentials, unrestricted environment dumps or private audit reports.

Checksums establish byte consistency, not independent authenticity. Repeated assertions are not independent security controls.

## Finding and risk management

Distinguish confirmed exposures, false positives and unresolved findings.

Risk acceptance requires documented scope, evidence, impact, likelihood, rationale, owner approval and reassessment triggers.

Accepted true positives remain genuine findings.

## Reference assessment

Historical repository validation covered five repositories and 56 reachable commits.

One historical true positive was accepted, two heuristic false positives were classified, and no active exposure was confirmed within the reviewed scope.

Credential migration recorded 868 successful assertion executions across 18 suites. The broader acceptance process recorded 1,282 successful assertion executions, including the migration results and repeated preservation checks.

These totals must not be added together.

Historical acceptance does not establish current publication readiness.

## Remaining validation limitations

| Control | Status |
|---|---|
| Tailnet access policy | Validated with limitations |
| External Ollama reachability | Negative IPv4 test completed with limitations |
| Docker isolation | Partially assessed; residual risk accepted |
| Ubuntu maintenance | Completed with documented limitations |
| Encrypted backups | Validated with warning |
| Selected-file restoration | Successful |
| Full database and disaster recovery | Untested |
| Reboot persistence | Deferred |
| Same-user credential isolation | Not established |
| Token scope, expiry and rotation recovery | Incompletely verified |
| Automated secret scanning | Implemented and validated with limitations; see [Secret Scanning](secret-scanning.md) |
| Forensic erasure and exhaustive detection | Not established |

Reassess limitations when deployment configuration or threat assumptions change.

## Publication acceptance

Review repository identity, intended remote, documentation links and effective Git identity.

Apply the secret scanning publication gate to the exact candidate bytes. Investigate findings, coverage discrepancies and errors.

Verify staged content against the reviewed candidate and obtain authorization before committing or pushing.

After publication, verify remote commit identity and intended file availability.

## Test management

Test Cases and Test Executions are maintained in [repository issues](https://github.com/AurelSto/homelab/issues).

The private [Engineering Project](https://github.com/users/AurelSto/projects/1) consolidates testing, defects, engineering activities and risks across the associated repositories.

Private evidence remains outside public repositories.
