---
title: Publish Unity package releases
section: Development
order: 90
audience: dev, admin
stage: stable
id: orbiters.development.unity-package-releases
domain: operations
type: how-to
owner: orbiters-engineering
lastVerified: 2026-12-25
---

# Publish Unity package releases

A change to the root `package.json` version starts **Build Release** when pushed
to the package repository's default branch. This publishes the package's existing
release artifacts and a Git tag named exactly after the version.

| Package | GitHub repository | Automatic release branch |
| --- | --- | --- |
| MCB | `Orbiters-cc/MyCustomBase` | `master` |
| ReFit | `Orbiters-cc/ReFit` | `master` |
| Unity Package Manager | `Orbiters-cc/Unity-Package-Manager` | `main` |
| Orbiters Toolkit | `Orbiters-cc/Toolkit` | `master` |
| My Avatar | `Orbiters-cc/MyAvatar` | `master` |
| Mixer | `Orbiters-cc/Mixer` | `master` |

## Publish a new version

1. Finish the package changes and set a new, unused version in `package.json`. Update its `url` to the ZIP for that same version and raise dependency minimums when the release uses new shared APIs or fixes.
2. Commit and push to the branch above, or merge a pull request into that branch.
3. Open **Actions > Build Release**. Check that `release-check`, `config`, and
   `build` all succeed, then inspect the tag and release assets under **Releases**.

The comparison uses the branch revision before the push and the final pushed
revision. A push containing several commits publishes the final version, including
when the version bump occurred before the last commit. A bump reverted within the
same push does not publish a release.

Other `package.json` edits can start the workflow, but the release jobs are skipped
when the version is unchanged. Pushes to other branches and tag pushes do not
start automatic releases. Pushing only the workflow configuration does not release
the current package version retroactively.

## ReFit 0.9.0, 25 December 2026

| Package | Version | Main changes |
| --- | --- | --- |
| ReFit | 0.9.0 | One elastic fit, skin weights from the body, skin covered at bent joints, faster fitting |
| My Avatar | 0.11.14 | Fit card without the Fix clipping switch |

MCB and My Avatar accept ReFit 0.8.0 or newer below 1.0.0, so neither has to be updated for it.
Toolkit did not change; its `RefitJob.FixClipping` has no effect with ReFit 0.9.0.

## Coordinated avatar-tool updates, 3 October 2026

Update these packages together so consumers receive the shared fitting, material,
posing and capture fixes from Toolkit:

| Package | Version | Main changes |
| --- | --- | --- |
| Orbiters Toolkit | 0.3.10 | Clothing pose and skinning, material surface maps, drawing pen support, Play Mode mirror overrides, thumbnail capture |
| MCB | 1.10.4 | Native custom-base humanoid definitions, comparison placement, original-body reuse, player compilation |
| My Avatar | 0.8.5 | Fit review actions, material repair, unchanged-thumbnail upload guard, drawing pen section and empty clothing section handling |
| ReFit | 0.5.3 | Cross-base coverage, smoothing, separated-leg fitting, parallel work and preparation caching |

The consumers require Toolkit 0.3.10 or newer within the 0.3 series. Optional ReFit and MCB
prompts now request versions containing these coordinated fixes.

Publish Toolkit before its consumers, then verify each GitHub release ZIP against
its manifest URL. Check the VPM feed separately: a successful GitHub workflow is
not proof that Creator Companion has received the updated listing. Clothing
fitting and the drawing pen retain their existing alpha status; these version
numbers do not change those feature stages.

## Skips and retries

The `release-check` job writes its decision to the run summary. Automatic runs skip
versions that already have a tag and newly created branches without a previous
revision. A missing or unreadable comparison revision or invalid version fails the
check instead of guessing that a release should be published.

For an intentional manual release or retry, use **Actions > Build Release > Run
workflow** and select the intended branch. Manual runs bypass the version-change
and existing-tag checks and retain the existing release workflow behavior. If a
failure happened after tag creation, inspect that tag and the partial release
before retrying; use the same intended source revision. For a changed package,
choose a new version rather than reusing a published version.

Release runs share a concurrency group with cancellation of the running release
disabled. Wait for one release to finish before pushing another version: GitHub
concurrency permits one running and one pending run and may replace older pending
runs when more are queued.

## Repository configuration

GitHub Actions must be enabled, the repository variable `PACKAGE_NAME` must be set,
and repository policy must permit the existing actions and `contents: write` for
the build job. The `PACKAGE_NAME` variables were checked in all seven active repositories on 2026-10-02. The automatic trigger requires no additional secret or
personal access token.

Use a normal authenticated Git push or pull-request merge for version bumps.
Events caused by a workflow using its `GITHUB_TOKEN` generally do not start another
workflow; automation that commits version bumps needs an appropriate GitHub App
or personal access token if it is expected to trigger this release workflow.

My Avatar, Toolkit, ReFit and Mixer use the shared Orbiters VPM feed at
`https://orbiters.cc/vpm/orbiters/index.json`. Their published GitHub releases are
imported through signed release webhooks; they do not need a separate Pages
listing build. The VPM GitHub connection renews its GitHub App tokens
automatically; a reconnect is only needed after it was revoked or disconnected.
Then reconnect GitHub in the VPM tab and refresh the source to recover releases
published while disconnected. Adding a GitHub source creates its release webhook
when the connected account administers the repository.

Package archive checks must list that package's own required assets and declared
external assembly dependencies. Shared Toolkit styles belong to the Toolkit
archive, rather than being required in the MCB or My Avatar archive.

The existing packaging and downstream listing workflows remain responsible for
their own outputs. A successful release does not by itself verify that a VPM feed
has refreshed or that installation succeeds in Creator Companion.

See [GitHub's workflow triggers](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
for branch and path filtering, and
[workflow concurrency](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)
for queue behavior.
