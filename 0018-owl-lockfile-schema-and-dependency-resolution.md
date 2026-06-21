# MORE-0018 - Owl Lockfile Schema and Dependency Resolution

- **Status:** Draft
- **Proposed:** May 2026
- **Category:** Tooling, Package Management

## Summary

Define the serialization format for the `owl.lock` lockfile and specify the semver dependency resolution algorithm for local and remote dependencies managed by the Owl build tool.

## Motivation

While Owl currently supports remote dependency installation via URL/Git, it does not generate a reproducible lockfile (`owl.lock`). This causes builds to depend on the live state of remote repositories, compromising build reproducibility.

## Proposed Design

### 1. `owl.lock` Format

The lockfile will use a TOML-compatible format to unambiguously record dependency resolution metadata:

```toml
[locked]
version = "1.0.0"

[[dependency]]
name = "milib"
version = "1.2.3"
source = "git:https://github.com/user/milib.git"
commit = "abc1234567890def"
hash = "sha256:d5a1b3c4f5e6a7b8c9d0e1f2..."

[[dependency]]
name = "kioto"
version = "1.0.0"
source = "builtin"
```

The `hash` field represents the SHA-256 digest of the downloaded dependency source files stored under `$HOME/.owl/`.

### 2. Dependency Resolution Algorithm (Semver)

The resolution engine will process the requirements declared in `owl.toml` using these rules:

1.  **Range Resolution:** Dependencies declaring caret (`^`), tilde (`~`), or version range requirements are expanded to the latest compatible release.
2.  **Conflict Detection:** If two transitive dependencies require incompatible versions of the same package, the resolver fails with a descriptive error showing the dependency paths leading to the conflict.
3.  **Lockfile Integrity:** Successful resolution writes or updates the `owl.lock` file. Subsequent `owl compile` or `owl run` commands will strictly respect the version pins in the lockfile without querying remote indices.
