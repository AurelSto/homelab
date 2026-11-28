# Git Credential Management

## 1. Purpose and Scope

This guide describes secure HTTPS Git authentication for the shared Linux homelab and development environment. It documents the migration from persistent plaintext storage to Git's libsecret helper and GNOME Keyring, while preserving existing repository access and desktop and SSH workflows. It supplements the [Security Policy](../../SECURITY.md) and does not prescribe the same backend for every platform.

## 2. Credential Storage Architecture

```mermaid
flowchart TD
    D[Desktop session] --> G[Git credential subsystem]
    S[SSH session under the same user] --> G
    G --> H[git-credential-libsecret]
    H --> B[User D-Bus / Secret Service]
    B --> K[GNOME Keyring Login collection]
```

Git delegates credential retrieval and storage to its helper. Libsecret communicates with a Secret Service backend; GNOME Keyring supplies persistent storage in the reference implementation. The helper uses an absolute executable path, independent of interactive shell PATH settings. Desktop and SSH sessions under the same account can access the same unlocked collection. This is not a security isolation boundary.

## 3. Backend Selection

| Backend | Characteristics |
|---|---|
| credential-store | Persistent plaintext storage |
| credential-cache | Temporary in-memory caching |
| credential-libsecret | Secret Service backed storage |
| Git Credential Manager | Alternative authentication and storage workflows |
| SSH keys | Alternative Git transport and authentication |

Libsecret was selected because the existing desktop already provided Secret Service and GNOME Keyring, and the installed Git package supplied helper source. No external package repository or transport migration was required. Headless deployments may require a different design.

## 4. Prerequisites

Use a compatible Linux distribution, Git, a functioning user D-Bus session, a Secret Service backend, compiler, build tools, pkg-config and libsecret development headers. On Debian-derived systems inspect package availability:

```bash
git --version
dpkg-query -W git gnome-keyring libsecret-1-0
dpkg -L git | grep '/credential/libsecret/'
```

Package names and source locations vary. Prefer a trusted distribution-provided helper binary if available.

## 5. Helper Installation

### 5.1 Dependency review

Simulate installation and review proposed changes before approving them:

```bash
apt-get -s install build-essential pkg-config libsecret-1-dev
```

If appropriate for the reviewed environment:

```bash
sudo apt-get install build-essential pkg-config libsecret-1-dev
```

### 5.2 Source provenance and compilation

The reference package provided source under `/usr/share/doc/git/contrib/credential/libsecret/`. Verify package ownership and integrity before building. Run the following examples in Bash as the intended unprivileged user, stopping on errors.

```bash
dpkg -S /usr/share/doc/git/contrib/credential/libsecret/Makefile \
    /usr/share/doc/git/contrib/credential/libsecret/git-credential-libsecret.c
```

```bash
umask 077
build_dir="$(mktemp -d "$HOME/git-libsecret-build-XXXXXX")"
cp /usr/share/doc/git/contrib/credential/libsecret/Makefile "$build_dir/"
cp /usr/share/doc/git/contrib/credential/libsecret/git-credential-libsecret.c "$build_dir/"
make -C "$build_dir" -j1
file "$build_dir/git-credential-libsecret"
ldd "$build_dir/git-credential-libsecret"
```

Use `ldd` only on trusted executables. Verify that dependencies resolve. Keep build artifacts outside the public repository.

### 5.3 User-level installation

Inspect directory ownership, permissions, symlinks and existing files before installation. Do not overwrite an existing helper without a recovery plan. For a new destination in a controlled environment:

```bash
(
    set -eu
    mkdir -p "$HOME/.local/bin"
    target="$HOME/.local/bin/git-credential-libsecret"
    test ! -e "$target"
    test ! -L "$target"
    install -m 0700 "$build_dir/git-credential-libsecret" "$target"
    sha256sum "$target"
)
```

These destination checks are not atomic against concurrent filesystem changes. Retain the accepted checksum privately. A checksum establishes consistency with a baseline, not independent authenticity. A locally compiled helper requires explicit maintenance.

## 6. Pre-Migration Assessment

### 6.1 Effective configuration

Review system, global, local and conditional configuration in each repository and outside repositories. Inspect helper accumulation, URL-specific settings, custom stores, authorization headers, URL rewriting and environment overrides. Do not publish unrestricted configuration dumps.

```bash
git config --includes --show-scope --name-only --get-regexp '^credential\.'
```

Even names-only output can contain private hostnames or usernames. No matching settings may produce a nonzero exit status.

### 6.2 Existing storage

Inspect metadata, not contents, of `~/.git-credentials` and `${XDG_CONFIG_HOME:-$HOME/.config}/git/credentials`, plus any configured custom paths. Establish which contexts depend on the credential. Do not print tokens, copy them to the clipboard or enable tracing.

### 6.3 Secret Service

```bash
busctl --user --no-pager --auto-start=no \
    call org.freedesktop.DBus /org/freedesktop/DBus \
    org.freedesktop.DBus NameHasOwner s org.freedesktop.secrets
```

`b true` establishes service ownership, not collection accessibility. Review the intended persistent collection and password protection through a trusted keyring interface. Do not reset an existing keyring. Check for conflicting entries and preserve unrelated credentials.

### 6.4 Synthetic validation

Use a random synthetic identity and reserved `.invalid` domain, with no network authentication. Verify initial absence, storage, exact retrieval in memory, collection placement, intended session access, targeted removal and restoration of the original inventory. A helper can return successfully with username fields but no password; empty output and exit status alone are insufficient tests.

## 7. Controlled Credential Migration

```mermaid
flowchart TD
    A[Inspect configuration and storage] --> B[Synthetic lifecycle validation]
    B --> C[Secure real credential transfer]
    C --> D[Exact retrieval comparison]
    D --> E[Activate helper]
    E --> F[Desktop and SSH checks]
    F --> G[Read-only remote authentication]
    G --> H[Authorize plaintext removal]
    H --> I[Controlled unlink]
    I --> J[Independent post-removal checks]
```

The reference migration used a controlled local program to transfer the existing credential directly to the helper. It checked protocol, host, identity, scope, absence of conflicting entries, exact retrieved username and password, and preservation of unrelated items. Comparisons occurred in memory; values were excluded from reports and command-line arguments. The original file remained available until acceptance of the replacement backend.

Stop on failure. A failed verification does not prove that storage failed; repeating a store operation may overwrite or duplicate an item. Do not automatically erase credentials. A generic real-token transfer script is intentionally omitted because storage formats and scopes must be reviewed for each deployment.

## 8. Git Configuration

Preserve the existing configuration in a protected private backup before activation. For a reviewed configuration without conflicting helpers, the reference activation was equivalent to:

```bash
git config --global --replace-all credential.helper \
    "$HOME/.local/bin/git-credential-libsecret"
```

This changes global behavior. Git can accumulate helpers across scopes; replacing a global entry does not remove system or local entries. An empty helper entry resets earlier accumulated helpers, but the complete effective configuration must be reviewed. The reference environment verified one exclusive global libsecret helper in all applicable contexts, with no plaintext fallback.

Before plaintext removal, restoring the previous configuration may provide temporary recovery. After removal, restoring the old store configuration alone cannot recover the credential. Do not recreate persistent plaintext storage as the default recovery method.

## 9. Authentication Validation

### 9.1 Local retrieval

Use normal Git credential resolution in each relevant context. Capture output inside a controlled program: unrestricted `git credential fill` can print the actual token. Verify protocol, host, username, nonempty credential, scope, consistency and absence of unexpected overrides. Compare against the original in memory while it remains available.

### 9.2 Desktop and SSH

Validate each native session separately without injecting another session's D-Bus address. Record backend availability and collection access state. The reference tests succeeded with the same user's desktop keyring unlocked. They did not establish availability before login, after logout or after reboot, nor isolation between same-user sessions.

### 9.3 Remote authentication

Use authorized read-only API requests with normal TLS verification. Do not place tokens in URLs, command-line arguments or logs. The reference checks verified the GitHub identity and access to intended repositories. Read-only success and repository permission metadata do not prove token-specific push authorization; validate that separately during authorized publication.

## 10. Plaintext Credential Removal

Only remove the original file after transfer, exact retrieval, normal helper activation, required session tests, remote authentication, recovery review and explicit authorization. Revalidate file identity and integrity immediately before removal. Avoid additional plaintext backups. The reference procedure used controlled unlink after checking ownership, permissions, identity and content.

After removal, confirm applicable plaintext paths are absent, repeat independent desktop and SSH retrieval and authorized read-only remote checks, and verify unrelated configuration remains unchanged.

Unlink is not forensic erasure: snapshots, backups, storage internals, memory and swap may retain artifacts. Rotate or revoke credentials when exposure warrants it. Do not use `git credential reject` to remove an obsolete file: it can erase the active credential from configured helpers.

## 11. Troubleshooting

| Symptom | Diagnostic direction |
|---|---|
| Secret Service unavailable | Check native user D-Bus and backend availability |
| Keyring locked | Review collection access through trusted desktop interface |
| SSH retrieval fails | Compare user identity, native session, helper permissions and effective configuration |
| Helper returns no password | Review scope and collection state before storing again |
| HTTP 403 | Review token expiry, repository selection and required permissions |

Do not expose D-Bus sockets or disable keyring password protection to make authentication work. Inspect global configuration metadata with `stat -c '%a %U %G %n' "$HOME/.gitconfig"`. The reference removed unnecessary group-write permission; review ACLs and sharing requirements before changing permissions. See [Troubleshooting](https://github.com/AurelSto/local-ai-dev/blob/main/TROUBLESHOOTING.md) for existing HTTP 403 guidance.

## 12. Recovery and Maintenance

Verify helper integrity and dependencies, effective configuration, Secret Service availability, collection access and credential scope. Review token validity through trusted account settings. Restore an appropriate secure configuration or provision a replacement credential if necessary. Preserve unrelated keyring items.

Use narrowly scoped, appropriately expiring tokens. Review permissions as responsibilities change and revoke credentials that are no longer needed or suspected compromised. The reference token's exact scope and expiry were not independently audited.

After Git or dependency updates, review helper compatibility and trusted source, rebuild or replace where appropriate, record a new integrity baseline, and repeat synthetic and authorized authentication checks.

A controlled reboot test should distinguish access before login, after normal login, through SSH after the expected login sequence, and while locked. Do not weaken login security or enable session persistence merely to satisfy a test. Recovery and rotation procedures require separate operational validation.

## 13. Validation Results and Limitations

| Validation area | Reference result |
|---|---|
| Synthetic lifecycle, cross-session retrieval and cleanup | Passed |
| Git credential integration | Passed |
| Real credential transfer and exact comparison | Passed |
| Exclusive effective helper configuration | Passed |
| Desktop and SSH retrieval | Passed under tested session conditions |
| Authenticated read-only remote requests | Passed |
| Controlled plaintext removal | Passed |
| Independent post-removal desktop and SSH checks | Passed |
| Repository and running infrastructure preservation | Passed |
| Reboot persistence | Deferred |
| Actual push authorization | Separate publication validation |
| Forensic erasure | Not established |
| Same-user session isolation | Not established |

Migration acceptance included 868 successful assertion executions across 18 successful suites, including repeated preservation checks, not 868 independent security controls. Failed historical attempts and separate diagnostic procedures were retained privately.

Exact comparison against the original credential occurred before removal and within the controlled removal procedure. Independent post-removal checks established consistency within their respective processes and successful authenticated identity verification; they did not independently compare against the deleted original or establish exact equality across separate session processes.

These are point-in-time observations, not assurance that every credential source or historical artifact has been eliminated.

## 14. Related Documentation

- [Security Policy](../../SECURITY.md)
- [AI Development Installation Guide](https://github.com/AurelSto/local-ai-dev/blob/main/INSTALLATION.md)
- [Troubleshooting](https://github.com/AurelSto/local-ai-dev/blob/main/TROUBLESHOOTING.md)
- [Secret Scanning](secret-scanning.md)
- [Git Privacy](git-privacy.md)
- [Security Validation](security-validation.md)

Private migration evidence and recovery records are intentionally excluded from the public repository.
