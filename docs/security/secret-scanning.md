# Secret Scanning

## 1. Purpose and Scope

This guide describes the secret detection and publication review methodology for the homelab and associated infrastructure and development repositories. It supplements the [Security Policy](../../SECURITY.md) and applies to reusable configuration, scripts, documentation and reachable Git history.

Secret scanning is a detective control, not proof that a repository contains no sensitive information. Git ignore rules, manual review, credential management and least privilege remain necessary.

## 2. Scanner Selection and Installation

The reference implementation used distribution-packaged Gitleaks 8.16.0. The examples below target its `detect` command interface; consult the installed version's help before using them with newer releases.

On compatible Debian or Ubuntu systems, review the package transaction before installation:

```bash
apt-get -s install gitleaks
sudo apt-get install gitleaks
```

Inspect the installed version and package integrity:

```bash
gitleaks version
dpkg -V gitleaks
gitleaks detect --help
```

Package verification compares installed files against package metadata; it is not independent proof of authenticity. Prefer trusted package sources and maintain the scanner and its rules. The reference version is not claimed to be current.

## 3. Private Scan Workspace

Run the following setup in Bash as the repository owner, outside any public repository. Keep the variables available in the same shell for subsequent examples.

```bash
umask 077
AUDIT_ROOT="$(mktemp -d "$HOME/gitleaks-review-XXXXXX")"
printf '[extend]\nuseDefault = true\n' > "$AUDIT_ROOT/scanner.toml"
REPO="$HOME/homelab"
```

Use a private directory with mode 0700 and restrict evidence files to mode 0600. Verify ownership, permissions and destination paths before writing. Do not commit reports, logs, synthetic values or recovery archives.

The explicit configuration extends the built-in rules. Unset inherited scanner configuration overrides and review repository-specific ignore files, baselines, exclusions and environment settings. An explicit configuration alone does not prove that every exclusion mechanism is disabled.

## 4. Synthetic Scanner Validation

Validate scanner behavior before relying on production results. Create a disposable private Git repository with an explicit test identity and no remote. Use randomly generated, non-production values shaped to match selected built-in rules. Never use a real credential.

The reference validation exercised AWS access-token and GitHub personal-access-token rules. It checked three scenarios:

| Scenario | Expected result |
|---|---|
| Clean committed history | No findings |
| History containing synthetic secrets later removed | Expected synthetic findings |
| Current files after removal | No findings |

Verify expected rule identities, finding counts, exit codes and absence of full synthetic values from redacted reports and logs. Retain evidence privately. Do not publish test values or push the disposable repository.

A successful synthetic test demonstrates selected scanner behavior, not complete rule coverage.

## 5. Reachable Git History Scanning

Establish repository identity, current HEAD, refs and working status before scanning. Review shallow history, partial clones, replacement refs, grafts and exclusions. Count reachable commits independently:

```bash
git -C "$REPO" rev-list --all --count
```

The reference history scan used all locally known refs and full history, with merge-parent diff handling where applicable:

```bash
SCAN_EXIT=0
env -u GITLEAKS_CONFIG gitleaks detect \
    --source "$REPO" \
    --config "$AUDIT_ROOT/scanner.toml" \
    --log-opts="--all --full-history -m" \
    --redact --no-banner --exit-code 10 \
    --report-format json \
    --report-path "$AUDIT_ROOT/history.json" \
    > "$AUDIT_ROOT/history.log" 2>&1 || SCAN_EXIT=$?
printf '%s\n' "$SCAN_EXIT" > "$AUDIT_ROOT/history.exit"
```

Use a fresh private workspace for each run to avoid overwriting previous evidence. Review the report and log privately. Do not print unrestricted report contents to a shared terminal.

This command does not fetch remote refs or scan every object in Git storage. Locally reachable history is the defined scope; unreachable objects, reflogs, remote-only refs, external clones and backups require separate assessment.

## 6. Independent Snapshot Verification

A scanner's reported commit count may differ from an independently enumerated reachable commit count. Investigate discrepancies rather than assuming they are harmless or that every commit was processed.

The reference audit supplemented history scanning with independent committed snapshots. The procedure enumerated commit trees, read regular Git blobs, verified object identities and reconstructed files in private temporary directories. Each snapshot was scanned in filesystem mode.

Reject unsafe paths, symlinks and unsupported object types rather than following them. Record skipped entries and limitations explicitly. Do not check out or execute historical code. Avoid altering the working repository.

The reference website audit reconciled five reachable commits through five independently scanned snapshots, covering 358 file instances and 75 unique Git blobs. Repeated file instances are not distinct files or independent security controls.

Snapshot scans complement history scans; they do not establish coverage of commit messages, unreachable objects or all binary content.

## 7. Unpublished Working Files

History scanning does not replace review of modified and untracked publication candidates. Establish an explicit allowlist of intended files, including relevant tracked files, and review ignored paths separately.

Copy only approved regular files into a private snapshot directory. Reject symlinks and paths outside the repository. Record source hashes and verify copied bytes. Preserve the original working tree and check its hashes again after scanning.

For an already prepared private snapshot, set `SNAPSHOT` to its verified absolute directory path and run:

```bash
SCAN_EXIT=0
env -u GITLEAKS_CONFIG gitleaks detect \
    --no-git --source "$SNAPSHOT" \
    --config "$AUDIT_ROOT/scanner.toml" \
    --redact --no-banner --exit-code 10 \
    --report-format json \
    --report-path "$AUDIT_ROOT/snapshot.json" \
    > "$AUDIT_ROOT/snapshot.log" 2>&1 || SCAN_EXIT=$?
printf '%s\n' "$SCAN_EXIT" > "$AUDIT_ROOT/snapshot.exit"
```

Do not point this example at a home directory or private service data. The snapshot must contain only the intended review scope. Remove temporary copies through a separately reviewed cleanup procedure; deletion is not forensic erasure.

## 8. Exit Codes and Coverage Reconciliation

| Result | Interpretation for the commands above |
|---|---|
| 0 | Scanner reports no findings; inspect coverage and diagnostics |
| 10 | Configured finding exit code; investigate findings |
| Other nonzero | Execution or configuration failure; investigate before acceptance |

Validate JSON report structure, finding counts, log diagnostics, exit status and expected scope together. A missing or malformed report is not a clean result. Expected finding notifications may be logged as warnings; distinguish these from actual scanner failures or skipped content.

Record scanner version, configuration fingerprint, repository HEAD, refs, reachable commit count, scanner-reported counts, snapshot inventory and known exclusions. Do not silently discard failed attempts. Correct the cause and retain the original evidence privately.

## 9. Finding Classification and Remediation

Classify findings based on actual context, not the rule name alone.

- **True positive:** sensitive material is present or was historically present. Assess exposure, revoke or rotate affected credentials where appropriate, and evaluate dependent data and services.
- **False positive:** the matched content is demonstrably non-sensitive. Record the evidence and rationale without weakening unrelated rules.
- **Unresolved:** insufficient evidence to classify safely. Block publication until resolved or formally assessed and authorized.

A historical cryptographic key may protect stored data rather than authenticate API requests. Determine its actual function before changing it; careless rotation can make encrypted data inaccessible.

Removing a value from current files does not remove it from history. History rewriting requires explicit authorization, recovery preparation and collaborator coordination. See [Git Privacy](git-privacy.md).

An accepted residual risk remains a true positive when the underlying finding is genuine. Document the owner decision, impact, assumptions, remaining uncertainty and review triggers privately. Do not treat risk acceptance as proof of revocation or absence of exposure.

## 10. Reference Audit Results

The reference audit covered five repositories and 56 locally reachable commits, using history scans and supplementary committed snapshot verification where needed.

| Area | Observed result |
|---|---|
| Reachable repository history | Five repositories; 56 commits reconciled |
| Supplementary website snapshots | Five snapshots; 358 file instances |
| Selected unpublished working files | 17 files across two repositories |
| Confirmed historical sensitive finding | One; residual risk formally accepted |
| Confirmed active exposures within reviewed scope | None identified |
| Unresolved detected findings at acceptance | None |

Two heuristic false-positive matches involving the same non-sensitive configuration value were also assessed. These are not evidence of two distinct exposed credentials.

The working-file scans were point-in-time observations. Historical working-file fingerprints were not independently compared with the latest publication candidates during final private audit reconciliation. A fresh publication scan is required.

Private evidence contains detailed findings and acceptance records. This guide intentionally excludes sensitive values, exact finding locations, private identifiers and recovery archive contents.

## 11. Publication Gate

Before committing and publishing changes:

1. Review the exact intended file inventory and Git ignore behavior.
2. Inspect documentation, configuration and scripts for personal information, credentials and sensitive infrastructure details.
3. Scan the current publication candidate using an explicit private snapshot.
4. Review reachable history and reconcile scanner coverage.
5. Investigate findings, errors, unexpected warnings and exclusions.
6. Verify the staged content matches the reviewed candidate; repeat scanning if it changes.
7. Confirm repository identity and intended remote destination without exposing embedded credentials.
8. Obtain authorization before committing or pushing.

Stop on unresolved sensitive findings or material validation failures. Do not rely on a previous clean scan of different bytes. Keep the final scan evidence private and retain sanitized acceptance results.

## 12. Evidence Protection and Limitations

Redaction reduces disclosure risk but does not guarantee that every sensitive detail is removed. Reports may contain paths, commit metadata, contextual text and partial matches. Protect all raw evidence, including logs and failed runs.

The reference methodology does not establish exhaustive detection of unknown secret formats, encoded or encrypted material, all binary files, ignored data, unreachable history or external copies. It does not prove that previously exposed credentials have been revoked or that historical plaintext has been forensically erased.

Checksums demonstrate consistency with recorded bytes, not independent authenticity. Repeated assertions are not independent security controls. Review access permissions, retention and recovery arrangements for private evidence.

## 13. Maintenance and Automation

Repeat scanning after changes to publication candidates, scanner versions, rules or repository scope. Reassess accepted findings when assumptions change.

Pre-commit scanning and CI-based scanning are recommended future controls. They were not implemented or accepted as operational controls in the reference audit. Automation should use reviewed rules, fail appropriately on findings or errors, protect report contents and avoid exposing secrets in build logs.

## 14. Related Documentation

- [Security Policy](../../SECURITY.md)
- [Git Credential Management](git-credential-management.md)
- [Git Privacy](git-privacy.md)
- [Security Validation](security-validation.md)
- [Homelab Architecture](../../ARCHITECTURE.md)
- [Gitleaks upstream project](https://github.com/gitleaks/gitleaks)
