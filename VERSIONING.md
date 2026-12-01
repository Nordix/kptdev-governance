# Versioning

This document describes the versioning strategy for the kpt project.

## Semantic Versioning (SemVer)

We use a ***modified***[^1][^2] kind of [semantic versioning](https://semver.org/) for all release artifacts.
Releases with a fully specified version (e.g. `vX.Y.Z`) should
not change, except in extreme circumstances[^3].

## Pre-release Versions

Pre-releases use the form `vX.Y.Z-pre.<N>`, where `<N>` is an integer that
increases by one for each successive pre-release, starting at `1` (matching the
pattern `v1.2.3-pre.[0-9]+`). For example: `v1.2.3-pre.1`, `v1.2.3-pre.2`.

- `-pre.<N>` is the single, canonical identifier the kpt project uses to mark a
  pre-release.
- A pre-release publishes its own immutable version tag (e.g. `v1.2.3-pre.1`)
  and MUST NOT move the mutable `stable`, floating `vX.Y` / `vX`, or `latest`
  tags (see below).

## Floating Tags

We support abbreviated SemVer tags as floating tags:

- `v<major>.<minor>` always points to the latest patch release within that
  minor version. For example, `v1.2` initially points to `v1.2.0`. After
  `v1.2.1` is released, `v1.2` is updated to point to `v1.2.1`.

- `v<major>` always points to the latest release within that major version.
  For example, `v1` initially points to `v1.2.0`. After `v1.3.0` is released,
  `v1` is updated to point to `v1.3.0`.

These floating tags apply to container images and CLI binaries. They track only
non-prerelease releases and are never moved to a pre-release (see
[Pre-release Versions](#pre-release-versions)). If Go modules are published,
they use fully specified versions (`vX.Y.Z`) and do not use floating tags.

## Latest Tag

The `latest` tag is supported on all container images and points to the most
recent development build. It is updated on every merge to the `main` branch.
The `latest` tag provides no compatibility or stability guarantee and should
only be used for testing and development, never in production environments.

## Stable Tag

The `stable` tag is supported on all container images and points to the most
recent non-prerelease release. It is updated on every GitHub Release that is
not marked as a pre-release.

- Pre-releases (`vX.Y.Z-pre.<N>`, e.g. `v1.2.3-pre.1`; see
  [Pre-release Versions](#pre-release-versions)) publish their own immutable
  version tag including the pre-release identifier (e.g. `v1.2.3-pre.1`, not
  `v1.2.3`). The automated release process MUST NOT move the `stable` tag for a
  pre-release.
- If a repository has not yet published any non-prerelease release, `stable` is
  not published until the first such release exists.
- `stable` normally follows the latest release automatically. Re-pointing
  `stable` to an older release is a manual, permission-gated action performed by
  a maintainer.

Unlike immutable `vX.Y.Z` tags, `stable` is mutable and moves forward with each
new non-prerelease release. Pin the full `vX.Y.Z` version for reproducible
builds.

### Scope: images and binaries

The mutable `latest` and `stable` tags apply to container images. CLI binaries
and other release archives continue to use immutable `vX.Y.Z` tags and the
floating `vX.Y` / `vX` tags.

## Breaking Changes

A breaking change is one that a user has to act on to keep their setup working.
It has two kinds, and they follow different rules.

### Go APIs (published Go modules)

A Go API breaking change is a change to an exported identifier, a signature, or
documented behaviour of a published Go module (for example `github.com/kptdev/kpt/api`,
the krm-functions-sdk `go/fn` module, or porch's `api` module).

Within a v1+ major version, a Go API breaking change MAY ship in a minor release.
Because Go's import path does not change in that case, the following MUST hold for
such a release:

- The release notes list each breaking change, with the identifier affected and the
  replacement, if any.
- Dependent modules in this project that import the changed module are updated and
  tested against it before the release is tagged. The bump changes must be merged,
  or ready to merge, before the tag exists.
- The change is announced in the release notes as breaking, not as a feature.

A Go API breaking change MUST be preceded by a deprecation in an earlier minor
release, unless the change fixes a security issue or a correctness bug that cannot be
fixed any other way.

### Behaviour (CLI, functions, images, packages)

A behaviour breaking change is one where, for a given valid input, the CLI, a
function, an image, or a package produces a different result on a user-facing
surface, or a previously accepted input is no longer accepted.

Behaviour breaking changes MAY ship in a minor release for v1+ with the same release
notes requirement as above. For v0.x, the minor rules in this document apply.

## Backward Compatibility

For versions v1.0.0 and later:

- **Major version bump**: breaking changes to a Go API that require a Go module
  import path change (e.g. `module/v2`), and any other breaking change that the
  project decides needs a new major version.
- **Minor version bump**: new features and improvements. It MAY contain breaking
  changes, as described in [Breaking Changes](#breaking-changes).
- **Patch version bump**: bug fixes, security fixes, and dependency-only changes
  (see [Patch Releases](#patch-releases)). A patch MUST NOT add new features.

For pre v1.0.0 versions (major version is always `0`):

- **Minor version bump**: may contain breaking changes. SemVer allows breaking
  changes at any time before v1.0.0. Additionally, Go modules require major
  versions v2+ to use a different import path (for example, `module/v2`). While
  a major version bump is the conventional way to signal a breaking change for
  stable (v1+) APIs, bumping from v0 to v1 would indicate that the API is now
  stable, which we are not yet ready to do. Therefore, during the v0.x phase,
  breaking changes are communicated through minor version bumps instead.
- **Patch version bump**: bug fixes, security fixes, and dependency-only changes
  (see [Patch Releases](#patch-releases)). A patch MUST NOT add new features.

Pre-release versions (`vX.Y.Z-pre.<N>`, e.g. `v1.0.0-pre.1`) are unstable and
may contain breaking changes between any two releases.

## Patch Releases

A patch release contains bug fixes, security fixes, and dependency updates that do not
change behaviour. It contains no new features. A feature that is backward compatible
belongs in a minor release. Pre-releases are the exception: a pre-release MAY contain
feature changes.

## Dependency-Only Changes

A change that only updates a dependency, such as moving from a pre-release to a
stable version, with no change to behaviour, is a patch release.

## Compatibility Rules

These rules describe what each kind of surface promises within a major version.
A change that breaks one of them is a breaking change, and it follows the
[Breaking Changes](#breaking-changes) section.

### Packages

- The package format MUST NOT change.
- Optional fields MAY be added.

### Command Line

- Subcommands MUST NOT be removed.
- Subcommands SHOULD NOT change in meaning.
- Command line flags MUST NOT be deleted.
- Command line flags SHOULD NOT change in meaning.

### Go Code

- The behaviour of exported Go APIs MUST NOT change within a major version, except as
  permitted for Go APIs in [Breaking Changes](#breaking-changes).

The Go rule exists because of how Go resolves module versions. A module's major
version is part of its import path, so `github.com/kptdev/kpt/api` stays the same
path for every v1.x.y release. Go's minimal version selection picks the highest
version that any dependency requires, and `go get -u` moves consumers to the newest
minor and patch they can build against. A change to an exported API in a v1 minor
therefore reaches consumers without any change to their import path or their code,
and they only find out when their build breaks, or when behaviour changes under them.
A `/v2` path is the only signal Go provides for that, which is why a breaking change
to a Go API is normally a new major version. The breaking-change exception for Go
APIs exists so that a breaking change is possible within a v1 minor. It does not
remove the need to announce one.

## Multi-Module Repositories

Modules in a repository are either lock-step or independent.

Lock-step modules MUST share the same major and minor version for each release. Their
patch numbers MAY differ. A minor or major release of one lock-step module requires a
minor or major release of every other lock-step module in that repository. A patch
release of one lock-step module does not require a release of any other.

Independent modules are versioned on their own, with no shared numbers.

Each repository's release documentation names its lock-step modules. In the kpt
repository, `api`, the root module, and `cli` are lock-step. In `krm-functions-catalog`,
the function modules are independent.

Each release of a repository with lock-step modules MUST state the version users see,
which is the CLI's version, and list the version of each lock-step module.

## Release Tag Conventions

These rules apply to every tag a repository publishes.

- A release tag is `<prefix><version>`, where `<version>` is `vX.Y.Z` or
  `vX.Y.Z-pre.<N>`. The prefix is the module's directory for a nested Go module,
  and empty for the root module and for container images. See
  [Go Module Tags](#go-module-tags).
- A repository publishes one tag per module version. It MUST NOT publish two tags
  for the same module version, for example `functions/go/<name>/vX.Y.Z` and
  `<name>/vX.Y.Z`.
- A `vX.Y.Z` tag, once published, MUST NOT be moved or deleted. A fix is a new
  version. The exception is the extreme case in [Semantic Versioning](#semantic-versioning-semver).
- A pre-release tag, once published, MUST NOT be reused for a different commit.
- The only tags that move are `latest`, `stable`, and the floating `vX.Y` and `vX`
  tags, and only for the artifacts that [Floating Tags](#floating-tags) and
  [Stable Tag](#stable-tag) name.
- Release tags are created by the release process, not by hand.

### kpt repository

- `api/vX.Y.Z` is the kpt API module.
- `vX.Y.Z` is the kpt root library.
- `cli/vX.Y.Z` is the kpt CLI. Its version is the version users see.

The three modules are lock-step, so they share major and minor versions. Their patch
numbers may differ.

### krm-functions-catalog

- Functions: `functions/go/<name>/vX.Y.Z`.

The repository has no root module, so it publishes no root `vX.Y.Z` tag. Each function
is versioned independently. Existing tags in other forms, such as `<name>/vX.Y.Z`,
remain in place because published tags are not moved or deleted. No new tags are
created in those forms.

### krm-functions-sdk repository

- `go/fn/vX.Y.Z` is the SDK's `fn` module.

The repository has no root module, so it publishes no root `vX.Y.Z` tag. Existing root
tags remain in place because published tags are not moved or deleted.

### porch repository

- `api/vX.Y.Z` is the porch API module.
- `vX.Y.Z` is the porch root module.

The release process is described in `RELEASING.md`.

Porch tags from earlier version lines, such as `v3.x.y` and `v4.x.y`, remain in place
because published tags are not moved or deleted. No new tags are created on those
lines.

## Go Module Tags

Each published Go module is tagged with the prefix that matches its directory, and
the version after the prefix follows this document:

| Module | Directory | Tag example |
|---|---|---|
| kpt/api | `api/` | `api/v1.2.0` |
| kpt root | `.` | `v1.2.0` |
| kpt CLI | `cli/` | `cli/v1.2.0` |
| krm-functions-sdk fn | `go/fn/` | `go/fn/v1.2.0` |
| catalog function | `functions/go/<name>/` | `functions/go/<name>/v0.3.1` |
| porch api | `api/` | `api/v1.0.3` |
| porch root | `.` | `v1.6.3` |

A module's tag points at a commit where that module's `go.mod` requires its dependencies
at tagged versions.

## Released Modules

A released Go module MUST NOT require:

- a pre-release version of any project module, or
- a pseudo-version of any project module.

Pre-releases may be used on `main` and in testing. The release process must reject
any released module that breaks this rule.

## Cross-Repository Releases

Modules in different repositories are released in dependency order. A release that
depends on another repository's module MUST NOT be tagged until that module has a
stable release that it can require.

## Release Artifacts

Each released Go module has a git tag. A module MAY have a GitHub Release object, but
the presence of a Release object is not required. Container images and CLI binaries
follow the floating and `stable` tag rules above.

## Deprecation and Removal

A feature, flag, function, or module MUST be marked deprecated in a minor release
before it is removed, and the deprecation MUST stay for at least one further minor
release. Removal is a breaking change under the rules above.

## Catalog Functions

Each catalog function is versioned independently. A change to one function's output
is breaking for that function only, and its version follows the rules above. The
floating `vX.Y` and `vX` tags and `latest` and `stable` apply to each function's image,
not to the repository.

## Enforcement

The release process enforces this policy. The release process is documented in
[RELEASING.md](RELEASING.md).

## Compatibility with Kubernetes

Cluster-facing commands (`kpt live`) support Kubernetes minor versions within one
minor version of the Kubernetes client library that the release is built with, in
either direction.

Packages and functions do not require a cluster. Functions that validate against a
Kubernetes schema take the schema version as configuration.

Each release states the Kubernetes minor versions it supports, as part of the release
process. A minor version is dropped when upstream Kubernetes no longer supports it.

## Best Practices

- Pin the full semantic version (`vX.Y.Z`) in CI and production for
  deterministic, reproducible builds.
- Use floating tags (`vX.Y`, `vX`) when you want to automatically receive
  security and bug fixes with less maintenance overhead.
- Avoid using the `latest` (development) tag in production; prefer `stable` or a
  pinned `vX.Y.Z` version.
- Read release notes before upgrading, especially across minor versions.

[^1]: In standard semantic versioning, minor versions cannot contain breaking changes.
[^2]: In standard semantic versioning, patch versions may only contain fixes.
[^3]: For example, a broken release may be addressed by replacing its image with a build that fails with a message directing users to a fixed version.
