# Publish RPM

Adds the `.rpm` files attached to one of your **GitHub Releases** to a **signed, self-hosted
dnf repository**, and uploads it over **rsync/SSH**. Meant to run after a release is published,
or by hand to publish an existing release.

## What it does

1. Downloads the release's `.rpm` assets (`pattern`, default `*.rpm`).
2. Pulls the whole repository from the server. The server holds the only copy, so nothing
   needs to live on your machine.
3. Copies in each package whose file name isn't there yet (into `<arch>/`) and signs it with
   `rpmsign`. Packages already published are skipped, so re-running for a release only rebuilds
   the metadata.
4. Rebuilds `repodata/` with `createrepo_c` and signs `repomd.xml` (`repomd.xml.asc`).
5. Uploads in an order clients never see half-done: packages and data files first, then
   `repomd.xml` and its signature together, then a `--delete` pass for superseded files. Other
   files in the repository's directory (an index page, `public.key`, an installer script) are
   pulled and pushed back untouched.

Steps 2 to 5 run under a lock on the server (a `<target>.publish-lock` directory beside the
repository), so two publishes to the same repository, from any repositories, take turns instead
of overwriting each other. A lock older than 30 minutes is treated as left by a crashed run and
taken over.

With `dry_run: true` it does everything except the upload, and prints what the upload would
change.

## Requirements

- A dnf repository directory on the server, laid out as `<arch>/*.rpm` plus `repodata/`, served
  over HTTPS. Clients use `gpgcheck=1` and `repo_gpgcheck=1` with your public key.
- The signing key and server login as secrets on the calling repository (see below).
- The release's `.rpm` files attached to the GitHub Release.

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
  rpm:
    uses: gesslar/Maint/.github/workflows/PublishRpm.yaml@main
    with:
      tag: ${{ inputs.tag }}
    secrets:
      GPG_PRIVATE_KEY: ${{ secrets.GPG_PRIVATE_KEY }}
      GPG_PASSPHRASE: ${{ secrets.GPG_PASSPHRASE }}
      SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
      SFTP_SERVER: ${{ secrets.SFTP_SERVER }}
      SFTP_USERNAME: ${{ secrets.SFTP_USERNAME }}
      SFTP_TARGET_DIR: ${{ secrets.RPM_REPO }}
```

Make it `workflow_call` as well and call it from your release workflow to publish every release
automatically.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `tag` | (required) | Release tag in the calling repository whose packages to publish. |
| `pattern` | `*.rpm` | Glob of the release assets to publish. |
| `dry_run` | `false` | Do everything except the upload; print what it would change. |

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `GPG_PRIVATE_KEY` | ✅ | Armored private key that signs the packages and `repomd.xml`. |
| `GPG_PASSPHRASE` | ✅ | Its passphrase. |
| `SSH_PRIVATE_KEY` | ✅ | Private key for the server. |
| `SFTP_SERVER` | ✅ | Hostname of the server. |
| `SFTP_USERNAME` | ✅ | SSH username. |
| `SFTP_TARGET_DIR` | ✅ | The repository's directory on the server (relative to the login's home, or absolute). |
| `SSH_KNOWN_HOSTS` | | The server's `known_hosts` line(s). Without it the host key comes from `ssh-keyscan` on each run, unchecked (a warning says so). |
