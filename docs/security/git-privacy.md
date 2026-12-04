# Git Privacy

## Identity and metadata

Git commits contain separate author and committer identities and timestamps. Neither independently proves identity.

Identity configuration affects future commits, not existing history. Email privacy is distinct from credential protection and does not provide anonymity.

## Identity configuration

Review GitHub email privacy and private-email push protection settings. Obtain the exact account-specific noreply address from GitHub.

Replace these placeholders before execution:

~~~bash
git config --global user.name 'Your display name'
git config --global user.email 'YOUR-ACCOUNT-NOREPLY-ADDRESS'
~~~

Verify effective identity in each repository:

~~~bash
git config --show-origin --get user.name
git config --show-origin --get user.email
git var GIT_AUTHOR_IDENT
git var GIT_COMMITTER_IDENT
~~~

Local configuration, conditional includes and environment variables can override global settings. Review output privately.

## Historical review

Inspect locally reachable author and committer metadata:

~~~bash
git log --all --format='%h %an <%ae> | %cn <%ce>'
~~~

Review commit messages, annotated tags and published files separately. Local refs do not necessarily cover remote-only history, reflogs or external copies.

Prefer correcting future identity settings. Rewrite historical metadata only when the privacy benefit justifies the disruption and the owner explicitly approves.

For exposed credentials, prioritize revocation or rotation.

## Controlled history rewriting

1. Record repository identity, refs, commit counts and working state.
2. Create protected recovery bundles and separate backups of unpublished files.
3. Verify bundle coverage and checksums; test restoration where practical.
4. Use an isolated working copy and a reviewed tool such as git-filter-repo.
5. Restrict changes to approved identities and refs.
6. Compare file trees, commit counts, metadata and repository integrity.
7. Review signatures, tags, collaborators and downstream references.
8. Obtain separate authorization for remote history replacement.
9. Use an explicit force-with-lease tied to the verified remote tip.
10. Verify resulting remote refs and inspect a fresh clone where appropriate.

Stop if the remote tip changes.

Rewriting changes commit identifiers and invalidates signatures on changed objects. Recovery bundles do not automatically preserve ignored files, reflogs or configuration.

Keep recovery material private. Existing clones, forks, caches and hosting-provider retained objects may preserve original metadata.

## Reference audit

Five repositories were reviewed. Three underwent approved metadata remediation; two retained their history to preserve established history and signatures.

Future identity configuration was aligned across the reviewed repositories.

See [EX-HL-10: Git privacy and history integrity](https://github.com/AurelSto/homelab/issues/28).

GitHub account privacy settings, forensic erasure, every historical signature and restoration of every recovery backup were not independently verified.

## Publication

Verify effective author and committer identities, intended repository, remote destination and candidate content.

Apply the [Secret Scanning](secret-scanning.md) publication gate and obtain authorization before committing or pushing.

Keep private metadata inventories, audit logs and recovery bundles outside public repositories.

## Related documentation

- [Security Policy](../../SECURITY.md)
- [Git Credential Management](git-credential-management.md)
- [Security Validation](security-validation.md)
- [Git configuration reference](https://git-scm.com/docs/git-config)
