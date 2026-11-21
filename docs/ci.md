# CI

[`ci.yaml`](../.github/workflows/ci.yaml) runs on pushes to `main` and on
every PR. PRs run their own copy of the workflow, so workflow changes are
tested in the PR itself. Check them locally first with `mise run ci` (see
[Development](development.md#before-pushing)).

## Jobs

1. **Lint**: `mise run lint` and the Home Assistant app linter.
2. **Version**: `mise run version:check`.
3. **Build**: per architecture on native runners, then smoke tests (SQLite on
   both, PostgreSQL and MariaDB on amd64).
4. **Push** and **Publish**: push and sign the images (a separate per-architecture
   job, so the smoke tests run without permission to publish or sign), then the
   multi-arch manifest, to `ghcr.io/victor-vanherpt/ha-forgejo-app`.
5. **Release** (`main`): GitHub release `<version>` with the changelog notes,
   the image digests, how to verify the images' cosign signature, and the
   upstream Forgejo checksums (`mise run release:notes`).
   **Prerelease** (PRs): see [PR prereleases](#pr-prereleases).
6. **CI result**: fails unless every job that should have run succeeded. It is
   the only required status check, so a skipped, rejected or failed run never
   counts as passing.

## Who can run CI

- **Branches in this repository** (only people with write access can push
  them) run straight away, with permission to publish prereleases.
- **PRs from forks** only run after you approve them (the run shows
  **Approve and run workflows**; see
  [Repository settings](repository-settings.md)). **Review the diff first,
  including any workflow changes**: the run executes the PR's code and its copy
  of the workflow. Fork runs get a read-only token, so they build and test but
  publish no prerelease.

## PR prereleases

Every push to a PR from a branch in this repository publishes a prerelease
`<version>-pr-<number>-<commits>-<short sha>`, e.g. `17.0.0-3-pr-12-004-a8aa8e0`
for the 4th commit of PR #12 (see `mise run version:pr`). The zero-padded
commit count makes a PR's prereleases sort in order; each push is a new
version, so Home Assistant offers it as an update. It consists of:

- images tagged with that version,
- a `pr/<number>` branch holding just the Home Assistant repository with that
  version, and
- a GitHub prerelease explaining how to install it.

To test a PR in Home Assistant, add
`https://github.com/victor-vanherpt/ha-forgejo-app#pr/<number>` as a repository
and install **Forgejo (PR #n)** from it. Uninstall it and remove the repository
when done.

When the PR is merged or closed,
[`pr-cleanup.yaml`](../.github/workflows/pr-cleanup.yaml) deletes the
prerelease, the branch and the images.

## Nightly Forgejo updates

[`forgejo-update.yaml`](../.github/workflows/forgejo-update.yaml) runs every
night (and on demand from the Actions tab). It runs `mise run forgejo:pin` on
top of `main` and, when a newer stable Forgejo release exists, opens a PR from
the `forgejo-update` branch with the new version, checksums, app version and
changelog entry. If that PR is still open when `main` moves on or a newer
release comes out, the next run closes it and opens a new one, so its version
keeps matching what a squash merge will produce.

The PR links to the Forgejo release notes.

Nothing in the workflow can change `main`; you merge the PR. The work is split
so each credential can do only its part:

- **Check for a new Forgejo release** runs mise and the pin task with a
  read-only token. Its change is only taken if it touches nothing but
  `forgejo/Dockerfile`, `forgejo/config.yaml` and `forgejo/CHANGELOG.md`, since
  PR CI runs the repository's scripts with permission to publish.
- **Open the pull request** runs no third-party code. Its short-lived job token
  (Contents write) pushes the `forgejo-update` branch; the ruleset on `main`
  keeps it off `main`. PRs opened with the job token don't start CI, so the PR
  is opened with the `FORGEJO_UPDATE_TOKEN` secret (see
  [Repository settings](repository-settings.md)), which can only manage pull
  requests: it can't push, and without Contents write it can't merge either.
  Without a valid token the job fails, so an expired token shows up as a red
  run.

Closing an update PR skips that update until the proposed change differs, for
example when a newer Forgejo release comes out or `main` moves on.
