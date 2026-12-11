# Publish Flatpak

Adds the `.flatpak` bundles attached to one of your **GitHub Releases** to a **signed,
self-hosted Flatpak repository**, and uploads it over **rsync/SSH**. Meant to run after a
release is published, or by hand to publish an existing release.

## What it does

1. Downloads the release's `.flatpak` assets (`pattern`, default `*.flatpak`).
2. Checks the signing key against Maint's published key (`keys/gesslar.dev.asc` by default,
   fetched from the same Maint commit the workflow runs from) and stops if the fingerprints
   differ.
3. Pulls the whole site from the server: the OSTree repository in `repo/` and the files beside
   it. The server holds the only copy, so nothing needs to live on your machine. If there is no
   repository yet, it creates one.
4. Imports each bundle as a commit signed with your key. A bundle whose commit is already what
   its ref points at is skipped, so re-running for a release only rebuilds the summary.
5. Rebuilds the signed summary, the AppStream data software centres search, and static deltas
   (`flatpak build-update-repo`).
6. Writes `<remote_name>.flatpakrepo` (adds the remote), one `<app-id>.flatpakref` per app
   (installs it and adds the remote), and `public.key`. An app with several branches also gets
   `branches/<branch>/<app-id>.flatpakref` for each, and its `<app-id>.flatpakref` installs
   `default_branch`.
7. Uploads objects and deltas first, then the refs and the signed summary (renamed into place
   one after the other at the end, so only a client fetching in that instant can get a summary
   and signature that don't match, and a retry fixes it), then a `--delete` pass for pruned
   files. Other files in the
   directory (an index page, `.htaccess`) are pulled and pushed back untouched.

Steps 3 to 7 run under the same kind of server lock as [Publish RPM](Publish-Rpm.md): by default
a `<target>.publish-lock` directory beside the site, so the login needs write access to its
parent; `lock_dir` puts it elsewhere. Two publishes to the same repository take turns instead of
overwriting each other, and a lock untouched for 120 minutes is treated as left by a crashed run
and taken over; the job is limited to 90 minutes, so a running publish never gets there; it also
refreshes its lock at every step, and stops if it ever finds the lock taken over.

With `dry_run: true` it does everything except the upload, and prints what the upload would
change.

## Requirements

- A directory on the server served over HTTPS at `site_url`. Serve `.flatpakref` as
  `application/vnd.flatpak.ref` and `.flatpakrepo` as `application/vnd.flatpak.repo`, so
  browsers hand them to Flatpak.
- The signing key and server login as secrets on the calling repository (see below).
- The release's `.flatpak` bundles attached to the GitHub Release.

## Simplest example

```yaml
# .github/workflows/Publish.yaml
name: Publish

on:
  workflow_dispatch:
    inputs:
      tag:
        type: string
        required: true

jobs:
  flatpak:
    uses: gesslar/Maint/.github/workflows/PublishFlatpak.yaml@main
    with:
      tag: ${{ inputs.tag }}
      site_url: https://fp.example.dev
    secrets:
      GPG_PRIVATE_KEY: ${{ secrets.GPG_PRIVATE_KEY }}
      GPG_PASSPHRASE: ${{ secrets.GPG_PASSPHRASE }}
      SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
      SFTP_SERVER: ${{ secrets.SFTP_SERVER }}
      SFTP_USERNAME: ${{ secrets.SFTP_USERNAME }}
      SFTP_TARGET_DIR: ${{ secrets.FP_REPO }}
```

Make it `workflow_call` as well and call it from your release workflow to publish every release
automatically.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `tag` | (required) | Release tag in the calling repository whose bundles to publish. |
| `site_url` | (required) | Public URL of `SFTP_TARGET_DIR`, e.g. `https://fp.example.dev`. |
| `pattern` | `*.flatpak` | Glob of the release assets to publish. |
| `remote_name` | `gesslar` | Remote name users' Flatpak gives the repository; also the `.flatpakrepo` file name. |
| `title` | `remote_name` | The remote's title, shown by software centres. |
| `runtime_repo` | Flathub | Where clients get the runtimes the apps need (`RuntimeRepo=` in each `.flatpakref`). |
| `default_branch` | `stable` | For an app with several branches, the one `<app-id>.flatpakref` installs. An app with one branch always uses it. |
| `dry_run` | `false` | Do everything except the upload; print what it would change. |
| `public_key` | `keys/gesslar.dev.asc` | Path in gesslar/Maint of the public key the signing key must match. |
| `lock_dir` | `<target>.publish-lock` | Where on the server to hold the publish lock: a dedicated path the workflow creates and deletes, not an existing folder. A stale folder is removed only if it holds the workflow's `owner` file or is empty. |

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `GPG_PRIVATE_KEY` | ✅ | Armored private key that signs the commits and the summary. |
| `GPG_PASSPHRASE` | ✅ | Its passphrase. |
| `SSH_PRIVATE_KEY` | ✅ | Private key for the server. |
| `SFTP_SERVER` | ✅ | Hostname of the server. |
| `SFTP_USERNAME` | ✅ | SSH username. |
| `SFTP_TARGET_DIR` | ✅ | The site's directory on the server, holding `repo/` (relative to the login's home, or absolute). |
| `SSH_KNOWN_HOSTS` | | The server's `known_hosts` line(s). Without it the host key comes from `ssh-keyscan` on each run, unchecked (a warning says so). |
