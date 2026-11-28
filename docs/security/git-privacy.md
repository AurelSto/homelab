# Git Privacy

## 1. Purpose and Scope

This guide defines reusable Git metadata privacy practices for the homelab and associated development repositories. It complements the [Security Policy](../../SECURITY.md), [Git Credential Management](git-credential-management.md) and [Secret Scanning](secret-scanning.md).

Git identity privacy is distinct from authentication and secret protection. An email address in commit metadata is personal information, not necessarily an authentication secret. Treat actual exposed credentials according to the secret scanning and incident response procedures.

## 2. Git Identity and Metadata

Git commits contain separate author and committer names, email addresses and timestamps. The author identifies the original contributor; the committer identifies the person or process creating the commit object. Neither field independently proves identity. Cryptographic signatures provide a separate verification mechanism.

Changing Git configuration affects future commits, not existing commit objects. Rebases, amendments, merges and automated commits may produce different author and committer metadata. Review both fields before publication.

## 3. GitHub Email Privacy

In GitHub account email settings, review the options to keep email addresses private and block command-line pushes that expose private email addresses. Obtain the exact account-specific noreply address from those settings rather than constructing it from an assumed account identifier.

The following example uses placeholders; replace them before execution:

```bash
git config --global user.name 'Your display name'
git config --global user.email 'YOUR-ACCOUNT-NOREPLY-ADDRESS'
```

Global settings affect repositories using that configuration. Repository-local settings, conditional includes and environment variables can override them. Review the effective identity in each repository. The reference audit verified local Git identity configuration; GitHub account privacy toggles were not independently verified.

## 4. Local Identity Verification

Run these read-only commands in the intended repository, in a private terminal:

```bash
git config --show-origin --get user.name
git config --show-origin --get user.email
git var GIT_AUTHOR_IDENT
git var GIT_COMMITTER_IDENT
```

The output can contain personal information and local paths. Do not paste it into public issues or publish raw audit logs. Review overrides before changing configuration. Do not change another contributor's identity merely to make metadata uniform.

## 5. Historical Metadata Review

Inspect locally reachable commits using both author and committer fields:

```bash
git log --all --format='%h %an <%ae> | %cn <%ce>'
```

This is a private review command, not a public report generator. Reachable local refs do not necessarily include all remote branches, pull request refs, reflogs, unreachable objects or external copies. Fetching additional history is a separate operation that changes local refs and requires review.

Check commit messages, annotated tags, documentation and other published metadata separately. A noreply address reduces email disclosure but does not provide anonymity.

## 6. Decide Whether to Rewrite History

Prefer correcting future identity settings first. Evaluate historical exposure, repository visibility, collaboration, signatures, release references and the cost of changing commit identifiers.

History rewriting may be appropriate for a small repository with explicit owner approval and a meaningful privacy benefit. It is not automatically necessary for every historical email address. Preserve signed or shared history when the benefits of rewriting do not justify the disruption.

For exposed authentication secrets, prioritize revocation or rotation; rewriting history alone cannot invalidate a credential.

## 7. Recovery Preparation

Before an authorized rewrite, record the intended repository, refs, commit counts, working tree and index state. Prepare protected recovery bundles of the required refs and separate backups of unpublished working files. Verify checksums and inspect bundle coverage. A bundle does not automatically preserve ignored files, reflogs, configuration or unreachable objects.

Keep recovery material outside public repositories with restrictive access permissions. It may retain the very metadata or secrets being removed. Test restoration in an isolated location where practical. A checksum is not a restore test.

## 8. Controlled History Rewriting

Use an isolated working copy and a reviewed tool such as git-filter-repo for an approved metadata-only rewrite. Define exact identities and refs in scope; preserve unrelated contributors, file trees and commit messages unless a separate change is authorized.

Rewriting commit metadata changes commit identifiers and invalidates signatures on changed objects. Recreated commits may be unsigned. Preserve original signed history when signature continuity is required. Review affected tags and downstream references.

Compare original and rewritten tree sequences, commit counts, intended metadata, refs and repository integrity before replacing any branch. Do not operate on the only recovery copy.

## 9. Remote Publication and Coordination

A history replacement requires explicit authorization separate from ordinary documentation publication. Coordinate with collaborators, inspect branch protection and verify the intended remote branch tip. If replacement is approved, use an explicit force-with-lease tied to the verified expected remote object ID rather than an unconditional force push. Stop if the remote tip changes.

No executable history replacement command is provided here: the exact repository, branch, expected remote tip and recovery procedure must be established for each operation.

Verify the resulting remote refs and, where appropriate, inspect a fresh clone. Existing clones, forks, caches and hosting-provider retained objects may still contain the original metadata. A successful push does not prove removal from those locations.

## 10. Reference Audit Decisions

The reference review covered five repositories. Three received approved identity-history remediation; two retained their existing history after considering the limited incremental privacy benefit and the value of preserving established history and signatures. Future Git identity configuration was aligned across the reviewed repositories.

Recovery material and detailed metadata comparisons were retained privately. The review did not establish forensic erasure, deletion of external copies, independent verification of every historical signature or successful restoration of every backup. These limitations must remain explicit.

## 11. Publication Checklist

- Verify the intended repository and effective author and committer identities.
- Review historical metadata and document any accepted residual exposure.
- Inspect candidate files for personal identifiers and sensitive configuration.
- Apply the [Secret Scanning](secret-scanning.md) publication gate to the actual candidate bytes.
- Verify the intended remote without displaying embedded credentials.
- Obtain authorization before committing or pushing.
- Verify the resulting commit metadata and remote state after publication.

Do not publish private audit logs, recovery bundles or raw identity inventories. Review new automation and contributor workflows for unexpected identity overrides.

## 12. Related Documentation

- [Security Policy](../../SECURITY.md)
- [Git Credential Management](git-credential-management.md)
- [Secret Scanning](secret-scanning.md)
- [Security Validation](security-validation.md)
- [Git configuration reference](https://git-scm.com/docs/git-config)
- [GitHub email privacy documentation](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences)
