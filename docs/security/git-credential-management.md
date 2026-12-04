# Git Credential Management

## Architecture

Git HTTPS authentication uses a locally installed libsecret helper with GNOME Keyring as its persistent Secret Service backend.

Desktop and SSH sessions under the same user can access the unlocked collection. This is not a security isolation boundary.

Libsecret replaces persistent plaintext credential storage without changing Git transport. Headless environments may require a different backend.

## Installation

Prefer a trusted distribution-provided helper binary when available. The reference environment compiled the helper from distribution-packaged Git source.

Review dependencies and package provenance:

~~~bash
git --version
dpkg -L git | grep '/credential/libsecret/'
apt-get -s install build-essential pkg-config libsecret-1-dev
~~~

After reviewing the package transaction:

~~~bash
sudo apt-get install build-essential pkg-config libsecret-1-dev
~~~

Build as the intended unprivileged user in Bash:

~~~bash
umask 077
source_dir=/usr/share/doc/git/contrib/credential/libsecret

dpkg -S "$source_dir/Makefile" \
    "$source_dir/git-credential-libsecret.c"

build_dir="$(mktemp -d "$HOME/git-libsecret-build-XXXXXX")"
cp "$source_dir/Makefile" "$build_dir/"
cp "$source_dir/git-credential-libsecret.c" "$build_dir/"
make -C "$build_dir" -j1
file "$build_dir/git-credential-libsecret"
ldd "$build_dir/git-credential-libsecret"
~~~

Verify package integrity, source provenance and resolved dependencies. Use ldd only on trusted executables.

Inspect destination ownership, permissions and symlinks before installation:

~~~bash
(
    set -eu
    mkdir -p "$HOME/.local/bin"
    target="$HOME/.local/bin/git-credential-libsecret"
    test ! -e "$target"
    test ! -L "$target"
    install -m 0700 "$build_dir/git-credential-libsecret" "$target"
    sha256sum "$target"
)
~~~

Destination checks are not atomic against concurrent filesystem changes. Retain the checksum privately as an integrity baseline, not proof of authenticity.

## Migration preparation

Review effective Git configuration in every relevant repository and outside repositories:

~~~bash
git config --includes --show-scope --name-only \
    --get-regexp '^credential\.'
~~~

Inspect helper accumulation, URL-specific settings, authorization headers, URL rewriting and environment overrides privately.

Inspect metadata, not contents, of existing credential files:

- ~/.git-credentials
- ${XDG_CONFIG_HOME:-$HOME/.config}/git/credentials
- Configured custom credential stores

Check native Secret Service availability:

~~~bash
busctl --user --no-pager --auto-start=no \
    call org.freedesktop.DBus /org/freedesktop/DBus \
    org.freedesktop.DBus NameHasOwner s org.freedesktop.secrets
~~~

A true result establishes service ownership, not collection accessibility.

Verify the intended collection, password protection and absence of conflicting entries. Preserve unrelated credentials.

## Controlled migration

1. Preserve existing configuration in a protected private backup.
2. Validate synthetic credential storage, retrieval and removal using a reserved .invalid domain without network authentication.
3. Transfer the real credential directly through a controlled local program.
4. Compare retrieved username and password exactly in protected process memory.
5. Activate the helper and verify effective configuration.
6. Validate desktop and SSH retrieval independently.
7. Perform authorized read-only remote authentication.
8. Obtain approval before removing plaintext storage.
9. Revalidate file identity and integrity, then perform controlled unlink.
10. Repeat independent retrieval, authentication and preservation checks.

Never print credentials or place them in command arguments, URLs, logs or clipboard contents.

Stop on unexpected results. Successful helper execution does not necessarily mean a password was returned. Repeating storage operations can overwrite existing entries.

A generic real-token migration script is intentionally omitted because credential formats and scopes require individual review.

## Git configuration

For a reviewed configuration without conflicting helpers:

~~~bash
git config --global --replace-all credential.helper \
    "$HOME/.local/bin/git-credential-libsecret"
~~~

Git can accumulate helpers across configuration scopes. An empty helper entry resets earlier accumulated helpers. Verify the complete effective configuration rather than assuming global replacement removes every fallback.

The reference deployment verified exclusive libsecret usage without plaintext fallback.

Restoring the previous configuration cannot recover a credential after its original file has been removed.

## Validation

Use normal Git credential resolution inside a controlled program. Unrestricted git credential fill can disclose tokens.

Verify protocol, host, username, nonempty credential, scope and consistency.

Test desktop and SSH sessions separately without injecting another session's D-Bus address.

Read-only remote authentication must use normal TLS verification. It does not establish token-specific push authorization.

After plaintext removal, verify applicable files are absent and unrelated credentials and configuration remain unchanged.

Unlink is not forensic erasure. Backups, snapshots, memory and storage internals may retain artifacts. Rotate or revoke credentials when exposure warrants it.

Do not use git credential reject to remove an obsolete plaintext file; it may erase the active credential.

## Troubleshooting and maintenance

| Symptom | Review |
|---|---|
| Secret Service unavailable | Native user D-Bus and backend |
| Locked keyring | Trusted desktop keyring interface |
| SSH retrieval failure | User identity, session and helper configuration |
| Missing password | Credential scope and collection state |
| HTTP 403 | Token validity and repository permissions |

Do not expose D-Bus sockets or weaken keyring protection.

Review helper integrity, dependencies and compatibility after Git updates. Rebuild or replace the helper when necessary and establish a new integrity baseline.

Use narrowly scoped, appropriately expiring credentials. Preserve unrelated keyring entries during recovery.

## Reference results and limitations

Synthetic lifecycle validation, real credential migration, desktop and SSH retrieval, read-only remote authentication and controlled plaintext removal succeeded under tested conditions.

Migration acceptance recorded 868 successful assertion executions across 18 suites, including repeated preservation checks.

- [EX-HL-08: Synthetic lifecycle validation](https://github.com/AurelSto/homelab/issues/26)
- [EX-HL-09: Credential migration and authentication](https://github.com/AurelSto/homelab/issues/27)

Reboot persistence, locked-session behavior, same-user isolation, forensic erasure, token scope and expiry, and rotation recovery remain unverified or incompletely assessed.

Post-removal checks did not independently compare against the deleted original credential.

Private evidence remains outside the public repository.

## Related documentation

- [Security Policy](../../SECURITY.md)
- [Git Privacy](git-privacy.md)
- [Secret Scanning](secret-scanning.md)
- [Security Validation](security-validation.md)
