# Publish Winget

Opens the pull request that adds one of your **GitHub Releases** to **winget**, the Windows
Package Manager's community repository
([microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs)), using
[komac](https://github.com/russellbanks/Komac). Meant to run after a release is published, or by
hand to submit an existing release.

winget does not follow GitHub Releases or the Microsoft Store by itself: each version of a package
is a set of manifest files that someone adds to winget-pkgs by pull request. This workflow opens
that pull request.

## What it does

1. Lists the release's assets and keeps those matching `pattern` (default `*.exe`) as the
   installers. Stops if none match.
2. Checks whether winget-pkgs already has this version of the package. If it does, the run ends
   there with a notice, so re-running for a release does nothing.
3. Checks the token: that GitHub accepts it, that it is a classic token, and that it has the
   `public_repo` scope. komac's own error for a token that can't push is only "Ref cannot be
   created", and a dry run passes with any token, so this names the problem first.
4. Brings the token owner's fork of winget-pkgs up to date with upstream (see
   [The fork](#the-fork)).
5. Downloads the pinned komac release (`komac_version`) and checks the file against that
   release's checksums.
6. Runs `komac update`. komac downloads the installers, reads what it can from them (type,
   architecture, SHA-256), and copies the rest of the manifest from the package's newest published
   version. The release page becomes the manifest's `ReleaseNotesUrl`.
7. komac pushes the manifest to a new branch of the token owner's fork of winget-pkgs and opens
   the pull request against microsoft/winget-pkgs.
8. Writes the run's summary: a link to the new pull request, or what happened instead (the
   version was already there, the run was a dry run, or komac failed, with the end of its output).
   A dry run that fails gets the same failure summary.

Microsoft's automated checks and a moderator then merge the pull request, and the new version shows
up in `winget` some time after that. The workflow does not wait for either.

While a pull request for the same version is still open, komac stops with an error that links to
it.

With `dry_run: true` it builds the manifest and opens no pull request. The run's summary holds the
manifest, folded under "Manifest". The token is still checked and the fork is still brought up to
date.

## The fork

komac creates its branch in the fork at upstream's newest commit, and does not sync the fork first.
GitHub lets a token without the `workflow` scope create a branch only if the branch's workflow
files already exist, unchanged, on another branch of the same repository. winget-pkgs edits its
workflows now and then, so a fork that is left alone ends up refusing komac's branch, with "Ref
cannot be created".

The workflow therefore syncs the fork's default branch with upstream before komac runs. If GitHub
refuses the sync, the run warns and komac still tries. If komac's branch is then refused, it is
tried twice more, 30 seconds apart: a submit started seconds after a large sync has been refused
and then accepted a few minutes later.

If the run warns that the fork's workflow files differ from upstream's, sync the fork by hand
(**Sync fork** on its GitHub page) and run it again, or add the `workflow` scope to the token.

## Requirements

- The package is already in winget-pkgs. A first version is reviewed differently and is submitted
  by hand (`komac new`).
- The release's Windows installers are attached to the GitHub Release.
- The token's owner has a fork of microsoft/winget-pkgs, named `winget-pkgs`.

## Simplest example

```yaml
# .github/workflows/Winget.yaml
name: Winget

on:
  workflow_dispatch:
    inputs:
      tag:
        type: string
        required: true

jobs:
  winget:
    uses: gesslar/Maint/.github/workflows/PublishWinget.yaml@main
    with:
      tag: ${{ inputs.tag }}
      package: gesslar.mdv
    secrets:
      WINGET_TOKEN: ${{ secrets.WINGET_TOKEN }}
```

Make it `workflow_call` as well and call it from your release workflow to submit every release
automatically.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `tag` | (required) | Release tag in the calling repository to submit. |
| `package` | (required) | The package's identifier in winget-pkgs, e.g. `gesslar.mdv`. Its case must match the folder names there. |
| `pattern` | `*.exe` | Glob of the release assets that are Windows installers. Each match becomes an installer in the manifest. |
| `version` | the tag without a leading `v` | The version to record in winget. |
| `dry_run` | `false` | Build the manifest and print it; open no pull request. |
| `komac_version` | `2.17.2` | The komac release to run. |

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `WINGET_TOKEN` | ✅ | A classic personal access token with the `public_repo` scope. komac uses it to push to the owner's fork and to open the pull request. A fine-grained token can't open the pull request ([komac#310](https://github.com/russellbanks/Komac/issues/310)). |
