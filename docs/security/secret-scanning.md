# Secret Scanning

Secret scanning complements manual review, credential protection and least privilege.

## Automated controls

Implemented on 2026-12-26 across homelab, local-ai and local-ai-dev:

| Control | Implementation |
|---|---|
| Scanner | Gitleaks v8.30.1, checksum-verified release archive |
| Local pre-commit | Shared executable hook scanning staged changes |
| GitHub Actions | Full available Git history scanning |
| Failure handling | Findings and scanner errors block the commit or fail the CI job |
| Reporting | Raw scanner output suppressed |

The local hooks are user-local and do not automatically transfer to new clones.
CI push-triggered scanning was validated; pull request and manual triggers remain untested.

One historical finding in homelab was reviewed and accepted through a fingerprint-specific exception. The original failure and successful retest are preserved in the execution evidence.

### Validation evidence

- [Initial CI validation](https://github.com/AurelSto/local-ai-dev/issues/20)
- [Cross-repository CI validation](https://github.com/AurelSto/local-ai-dev/issues/21)
- [Pre-commit validation](https://github.com/AurelSto/homelab/issues/33)

## Historical manual scanner setup

The following manual-audit commands document the historical Gitleaks 8.16.0 reference implementation. Verify syntax compatibility before using them with other versions.

~~~bash
apt-get -s install gitleaks
sudo apt-get install gitleaks
gitleaks version
dpkg -V gitleaks
gitleaks detect --help
~~~

Review the package transaction before installation.

## Private workspace

Run in Bash as the repository owner:

~~~bash
umask 077
AUDIT_ROOT="$(mktemp -d "$HOME/gitleaks-review-XXXXXX")"
printf '[extend]\nuseDefault = true\n' > "$AUDIT_ROOT/scanner.toml"
REPO="$HOME/homelab"
~~~

Protect directories with mode 0700 and evidence files with mode 0600. Review scanner overrides, exclusions, ignore files and baselines.

## Synthetic validation

Use a disposable private repository without a remote and randomly generated non-production values.

Verify clean history, historical synthetic findings and clean current files after removal. Check rule identities, finding counts, exit codes and redaction.

The reference validation exercised AWS and GitHub token rules. This does not establish complete rule coverage.

## History scanning

Record repository identity, HEAD, refs and working status. Review shallow history, replacement refs and exclusions.

~~~bash
git -C "$REPO" rev-list --all --count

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
~~~

Reconcile scanner coverage with independently counted reachable commits.

Where coverage differs, reconstruct committed snapshots from verified Git blobs and scan them separately. Reject unsafe paths, symlinks and unsupported objects. Never execute historical code.

## Publication candidate scanning

Prepare a private snapshot containing only approved publication files, including relevant modified and untracked files. Verify source and copied file hashes.

Set SNAPSHOT to the verified snapshot directory:

~~~bash
SCAN_EXIT=0
env -u GITLEAKS_CONFIG gitleaks detect \
    --no-git --source "$SNAPSHOT" \
    --config "$AUDIT_ROOT/scanner.toml" \
    --redact --no-banner --exit-code 10 \
    --report-format json \
    --report-path "$AUDIT_ROOT/snapshot.json" \
    > "$AUDIT_ROOT/snapshot.log" 2>&1 || SCAN_EXIT=$?
printf '%s\n' "$SCAN_EXIT" > "$AUDIT_ROOT/snapshot.exit"
~~~

Use a fresh private workspace for each assessment.

## Result interpretation

| Exit code | Meaning |
|---|---|
| 0 | No reported findings |
| 10 | Configured finding exit code |
| Other nonzero | Investigate execution failure |

Validate report structure, counts, diagnostics and coverage together.

Classify findings as true positives, false positives or unresolved. Revoke or rotate exposed credentials where appropriate. Determine the purpose of cryptographic keys before rotation to avoid data loss.

Accepted residual risks remain genuine findings.

## Reference results

The historical assessment covered five repositories and 56 reachable commits, supplemented by committed snapshots.

One historical true positive was accepted, two heuristic false positives were classified, and no active exposure was confirmed within the reviewed scope.

See [EX-HL-11: Secret scanning and security audit](https://github.com/AurelSto/homelab/issues/29).

## Publication gate

1. Review intended files, ignored paths and sensitive metadata.
2. Scan reachable history and exact publication candidate bytes.
3. Reconcile coverage and investigate findings and errors.
4. Verify staged content matches the reviewed candidate.
5. Repeat scanning if candidate content changes.
6. Confirm repository identity and remote destination.
7. Obtain authorization before committing or pushing.

Stop on unresolved sensitive findings or material validation failures.

## Limitations and maintenance

Protect raw reports, including redacted reports and failed executions.

Scanning does not establish exhaustive detection, coverage of unreachable objects or external copies, credential revocation or forensic erasure.

Repeat assessments after relevant content, scanner or rule changes. Pre-commit and CI scanning are implemented complementary controls. They do not replace manual review or establish exhaustive detection coverage.

See [Security Validation](security-validation.md), [Git Privacy](git-privacy.md) and [Gitleaks](https://github.com/gitleaks/gitleaks).
