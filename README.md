# workflows

Reusable GitHub Actions workflows shared by every FuckAPK project repository.

## `build.yml`

Call it from a project repository:

```yaml
name: Build

on:
  push:
    branches:
      - main
    tags:
      - '*'
  # NOT `pull_request_target`: that event runs in the context of the *base* branch, so
  # `actions/checkout` builds `main` instead of the pull request.
  pull_request:
  workflow_dispatch:

jobs:
  build:
    uses: FuckAPK/workflows/.github/workflows/build.yml@v2
    permissions:
      contents: write
    secrets: inherit
```

### Jobs

| job | runs on | needs secrets | what it does |
|---|---|---|---|
| `verify` | pull request, branch push, manual run on a branch | no | `./gradlew assembleDebug` (cancels superseded runs on the same PR/branch) - this is what gates pull requests |
| `package` | **tag push only** (or a manual run against a tag) | yes | signs and assembles the release APK, uploads it as an artifact, generates grouped commit release notes, and attaches the APK to the GitHub release |

The two jobs are mutually exclusive: a tag push never builds the debug variant, and a branch
push or pull request never touches the signing secrets. `package` deliberately has no
`needs: verify`, because a job that depends on a skipped job is skipped as well.

A normal release flow is therefore: merge to `main` → `verify` turns green → push a tag →
`package` signs the APK and publishes the GitHub release with the commit changelog since the
previous tag.

### Release notes

On tag pushes, `package` generates Markdown release notes directly from non-merge git commits
between the previous reachable tag and `HEAD` (falling back to all commits for the first tag),
grouped by Conventional Commits (`Breaking Changes`, `Features`, `Bug Fixes`, `Performance`,
`Refactoring`, `Reverts`, `Documentation`, `Build & CI`, `Chores`, and `Other Changes`) with
commit links and a `Full Changelog` compare link.

### Why it is split this way

* Pull requests must not need signing secrets. Workflows triggered by a Dependabot pull
  request run as if they came from a fork: the token is read-only and **no repository
  secrets are available**. When the release signing step lived in the same job as the
  verification build, every Dependabot pull request failed for infrastructure reasons and
  dependency updates could never be validated.
* The caller must use `pull_request`, not `pull_request_target`. With
  `pull_request_target`, `actions/checkout` checks out the base branch, so the build
  validates `main` and the green check says nothing about the pull request.
* The signing secrets are declared `required: false` so the `verify` job can run without
  them.

### Versioning of this repository

Project repositories reference `@v2`, which is a floating major tag: move it when a change to
these workflows should reach the projects. A floating `@main` reference would silently change
ten repositories at once; a `@v2` tag makes that an explicit decision. `@v1` remains available
for repositories that have not yet migrated.
