## kpt release handling process

The diagram below shows which modules depend on which, from the `go.mod` files. An arrow points from a module to a module it requires. Modules at the bottom have no project dependencies and are released first.

```mermaid
graph BT
    kptapi["kpt api<br/>(kpt/api)"]
    kptroot["kpt root library<br/>(kpt)"]
    kptcli["kpt cli<br/>(kpt/cli)"]
    sdk["krm-functions-sdk<br/>(go/fn)"]
    catalog["krm-functions-catalog<br/>(functions, one module each)"]
    porchapi["porch api<br/>(porch/api)"]
    porch["porch root<br/>(porch)"]

    kptroot --> kptapi
    kptcli --> kptroot
    kptcli --> kptapi
    sdk --> kptapi
    catalog --> kptapi
    catalog --> sdk
    porchapi --> kptapi
    porch --> kptroot
    porch --> kptapi
    porch --> sdk
    porch --> catalog
    porch --> porchapi
```

This document describes how the kpt project releases its repositories. It is currently a work-in-progress, based on ongoing discussions in the kpt development team. The versioning rules it applies are in [VERSIONING.md](VERSIONING.md). If the two disagree, VERSIONING.md wins and this document should be fixed.

### Semantic Versioning

We follow semantic versioning. See [VERSIONING.md](VERSIONING.md) for the full versioning strategy,
including compatibility rules, floating tags, and breaking change definitions.

### Issue Triaging

Core maintainers take turns triaging the issue queue (week on, week off). The responsibilities of a triaging run are:

#### Issue tagging
* Bug, feature, question/support, documentation
* Simple fixes tagged as “good first issue”
* Good idea but not prioritised: “help wanted”

#### Addressing / channeling questions/support
* We expect discussion, so features, bugs can be tagged as “question” until a full understanding of the need is achieved

#### Allocating bugs to releases
* High severity bugs go into the next patch release
* Otherwise they go into the next minor release

#### Triaging feature requests:
* Differentiate between core features and kpt functions
* Significant features and breaking changes MUST be described in a “kpt improvement proposal”

#### PR Reviews
* TBD

### Merging PRs

A PR can only be merged only if:
* All tests are passing for that PR
* The PR has at least 2 approvals and the approvers are not from the same company.
* The PR has at least 2 approvals from the members of the [approvers](https://github.com/orgs/kptdev/teams/approvers)
  group and at least 1 approvals from a member of the [maintainers](https://github.com/orgs/kptdev/teams/maintainers)
  group
* The PR has an approval from one of the code owners of the repo. Code owners are defined in the CODEOWNERS file in each
  repo.
* The PR has has approvals from two maintainers from two organizations. The GitHub Review tool is used to approve
* The PR's milestone is set to the current Minor or Patch release. Ensure that in the course of Minor and Patch release work,
  you never merge PRs labeled with the next Major version. For example, while v1 is the current Major version,
  we do not merge PRs labeled with v2.x.

### Repositories and modules

| Repository | Modules | Lock-step | Tag examples |
|---|---|---|---|
| `kpt` | `api` (`api/`), root library (`.`), `cli` (`cli/`) | `api`, root, and `cli` share major and minor | `api/v1.2.0`, `v1.2.0`, `cli/v1.2.0` |
| `porch` | `api` (`api/`), root (`.`) | `api` and root share major and minor | `api/v1.0.3`, `v1.6.3` |
| `krm-functions-sdk` | `go/fn` | Single module | `go/fn/v1.2.0` |
| `krm-functions-catalog` | One module per function (`functions/go/<name>/`) | Independent | `functions/go/<name>/v0.3.1` |

Tags are created by the release process, never by hand, and a published tag is never moved, reused, or deleted. A fix is a new version.

### Release order

Modules are released in dependency order. A module MUST NOT be tagged until every module it requires at a final version has been tagged.

The current dependency graph, from the `go.mod` files, is:

1. `kpt/api`
2. `kpt` root library, which requires `kpt/api`
3. `kpt/cli`, which requires the root library and `kpt/api`
4. `krm-functions-sdk/go/fn`, which requires `kpt/api`
5. `krm-functions-catalog` functions, which require `kpt/api` and `go/fn`
6. `porch/api` and `porch` root, which require `kpt`, `kpt/api`, `go/fn`, and catalog functions

Each step is one release. Steps can run in one day, but the order is fixed.

### Release types

* Major: `vX.0.0`. Breaks compatibility. Needs a new import path for Go modules, as set out in [VERSIONING.md](VERSIONING.md).
* Minor: `vX.Y.0`. New features and improvements. May contain breaking changes for v1+ if the release notes say so.
* Patch: `vX.Y.Z`. Fixes and dependency-only changes. No features.

Lock-step modules release together at the same major and minor. A minor or major release of one lock-step module requires a minor or major release of the others in that repository.

### Release trains

The kpt, porch, and krm-functions-sdk repositories make three full releases a year, in spring, summer, and late in the year. This follows an approach similar to Kubernetes. In each release, kpt, porch, and krm-functions-sdk each step their minor version once. Patch releases follow between releases as required to fix bugs and security issues until the next full release comes along.

Each release runs in these phases. Dates are set by the maintainers and announced in advance.

1. Planning: the milestone is created, and any breaking change is described in a kpt improvement proposal.
2. Code freeze: a `release/<repo>-vX.Y` branch is cut from `main` in each repository that steps its minor version. Only fixes are merged to the release branch. `main` moves on to the next release.
3. Pre-releases: one or more `vX.Y.Z-pre.N` tags are published from the release branch for testing.
4. Final release: modules are tagged in the release order above, on the release branch.

Each of kpt, porch, and krm-functions-sdk steps its minor version once per release, so the minor numbers of these repositories are not required to match. Within a repository, lock-step modules still share a major and minor. The release notes for each release list the version of every component released, so users can see which versions work together.

The kpt project maintains release branches for the most recent three minor versions of each repository. Each minor version receives approximately one year of patch support. Patch releases are made from these branches.

kpt, porch, and krm-functions-sdk follow the release trains described above. KRM functions in krm-functions-catalog follow an independent release cycle for each function. Their versions are listed in the release notes for each train.

### Pre-releases

Any release may be preceded by pre-releases, using the form `vX.Y.Z-pre.<N>` as defined in [VERSIONING.md](VERSIONING.md#pre-release-versions), starting at `pre.1`.

A pre-release:

* publishes its own immutable tag and never moves `stable`, `latest`, or the floating tags
* MAY require a pre-release of a project module, so that a candidate set can be tested together
* MUST NOT require a pseudo-version of a project module

Pre-releases are how a lock-step set is validated before its final tags. Use a pre-release when you are unsure whether a set of modules works together.

### Release checklist

Every release, manual or automated, passes these checks before any tag is pushed.

1. The repository is on `main` (or on the release branch, for patch releases), clean, and up to date with upstream.
2. The release notes include every breaking change, with the identifier affected and its replacement, as VERSIONING.md requires.
3. The release is not a downgrade. The version is higher than the latest non-ignored tag in the same version line.
4. Tags older than 1 March 2026 are ignored when determining the latest version, as VERSIONING.md requires.
5. No `replace` directive is present in any `go.mod` for a final release.
6. No project module is required at a pseudo-version in any `go.mod`.
7. A final `go.mod` does not require a pre-release version of any project module.
8. Every module the release depends on has already been tagged at the version it requires.
9. `make gorelease` (or the equivalent) reports no unintended API changes for any Go module that changed.
10. The build and tests pass for every module in the release.

### Manual release process

This is the process to follow by hand until the automated release is trusted. It uses the same steps the automation will run.

1. Open a `Release vX.Y.Z` issue to track the work. List the modules, the release order, and the release notes owner.
2. Create a release branch from `main`, named `release/<repo>-vX.Y.Z`.
3. For each module in release order:
   1. Update its `require` lines to the versions of the modules it depends on, as already released in an earlier step. Remove any `replace` directives.
   2. Run `go mod tidy`.
   3. Run the build and tests for the module.
   4. Run the breaking-change check.
   5. Commit the change to the release branch.
4. Open a PR from the release branch to `main`. It needs two approvals from two organizations, as in [Merging PRs](#merging-prs).
5. Merge the PR to `main` with a merge commit, not a squash, so the release commit is traceable.
6. Tag each module's commit on `main` with its prefixed tag. Push all tags in one `git push` so they are published together.
7. Generate release notes scoped to each module's directory. For `kpt/api`, use `scripts/generate-folder-release-notes.sh --folder api --new-tag api/vX.Y.Z`.
8. Create the GitHub Release for each tag, attach the signed archives, and paste the release notes.
9. Update floating tags and `stable` only for container images and binaries, and only when the release is not a pre-release.
10. Record the release in the release issue and close it.

Release archives are signed with the release maintainer's GPG key, following the OpenTelemetry practice. Build provenance is attested by the existing provenance workflow. Confirm the exact workflow and signing steps against the kpt repo before relying on this.

### Automated release process

The manual process becomes a GitHub workflow in three stages. Each stage is reviewed before the next one starts.

1. Dry-run. A `workflow_dispatch` workflow takes the module set and versions as inputs. It runs every check in the release checklist and prints the tags it would create, without pushing anything. It runs in the `release` environment, which requires approval from two maintainers.
2. Pre-release. The workflow runs the full manual process for a `vX.Y.Z-pre.N` set, including tags. Pre-releases are tested by users before the final set is cut.
3. Final release. The workflow runs the full process for the final set and creates the GitHub Releases. Final releases require the same approvals as a pre-release.

The workflow uses a token that can only write tags and releases. It MUST NOT be able to push to `main`. Merging the release PR is still a human action with two approvals.

The existing multi-module release scripts in [PR #4869](https://github.com/kptdev/kpt/pull/4869) are the starting point for stage 1. That PR is not yet ready to merge, for the reasons discussed in [discussion #4888](https://github.com/kptdev/kpt/discussions/4888).

### Open questions

* How the release commit is produced. Option A (OpenTelemetry style) merges release commits to `main`. Option B (Kubernetes style) publishes from a separate mirror, with a bot that removes `replace` directives and creates pseudo-version-free tags. Option A is the one described above. Option B needs a mirror repository per module set.
* Whether `krm-functions-sdk` should keep a root tag. VERSIONING.md says it should not, but the repository currently has a root `v1.0.4` tag.
* Whether `krm-functions-catalog` should keep both `<name>/vX.Y.Z` and `functions/go/<name>/vX.Y.Z` tags. VERSIONING.md says a module must not have two tags.
