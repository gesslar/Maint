# Publish Deb

Adds the `.deb` files attached to one of your **GitHub Releases** to a **signed, self-hosted APT
repository**, and uploads it over **rsync/SSH**. Meant to run after a release is published, or by
hand to publish an existing release.

## What it does

1. Downloads the release's `.deb` assets (`pattern`, default `*.deb`).
2. Checks the signing key against Maint's published key (`keys/gesslar.dev.asc` by default,
   fetched from the same Maint commit the workflow runs from) and stops if the fingerprints
   differ.
3. Pulls the whole repository from the server. The server holds the only copy, so nothing needs
   to live on your machine, and there is no reprepro database: every index is rebuilt from the
   pool.
4. Copies each package into `pool/<component>/<prefix>/<source>/` under Debian's
   `<package>_<version>_<arch>.deb` name. One already there is skipped, so re-running for a
   release only rebuilds the indexes. Older versions stay in the pool; apt installs the newest.
5. Rebuilds the component's indexes under `dists/<codename>/`: a `Packages` index per
   architecture with every version (`dpkg-scanpackages --multiversion`; `all` packages go into
   each), plus the app catalogue (see below). Other components under the same codename are left as
   they are. Then writes `Release` with `apt-ftparchive`, listing every component and architecture
   there, signed as `InRelease` and `Release.gpg`.
6. Uploads the pool first, then `dists/` (renamed into place one after the other at the end, so
   only a client fetching in that instant can get a `Release` and index that don't match, and a
   retry fixes it), then a `--delete` pass. Other files in the repository's directory (an index
   page, `public.key`, an installer script) are pulled and pushed back untouched.

Steps 3 to 6 run under the same server lock as [Publish RPM](Publish-Rpm.md): by default a
`<target>.publish-lock` directory beside the repository, so the login needs write access to its
parent; `lock_dir` puts it elsewhere. Two publishes to the same repository take turns instead of
overwriting each other. A lock untouched for 120 minutes is treated as left by a crashed run and
taken over; the job is limited to 90 minutes, so a running publish never gets there, and it also
refreshes its lock at every step and stops if it ever finds the lock taken over.

With `dry_run: true` it does everything except the upload, and prints what the upload would
change.

## App catalogue

Software centers (Discover, GNOME Software) take an app's name, icon, developer and screenshots
from a catalogue the repository publishes, not from the package. Without one they list the bare
package, with no icon and an unknown author.

The workflow makes that catalogue (AppStream, in Debian's DEP-11 format, under
`dists/<codename>/<component>/dep11/`) from the newest version of every package that ships a
`/usr/share/metainfo/*.xml` file, whichever release added it. There is nothing to configure, and
packages without that file are left out. If an app's data can't be processed, it is left out with a
warning and the publish goes on.

The job's container runs privileged for this: `appstreamcli` decodes icons in a sandbox of its
own, which can't be set up inside an ordinary container.

To add the catalogue to a repository you have already published, run the workflow again for any
release.

## Requirements

- A directory on the server served over HTTPS. Clients add it with
  `deb [signed-by=/usr/share/keyrings/<name>.gpg] https://<host> <codename> <component>`.
- The signing key and server login as secrets on the calling repository (see below).
- The release's `.deb` files attached to the GitHub Release.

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
  deb:
    uses: gesslar/Maint/.github/workflows/PublishDeb.yaml@main
    with:
      tag: ${{ inputs.tag }}
    secrets:
      GPG_PRIVATE_KEY: ${{ secrets.GPG_PRIVATE_KEY }}
      GPG_PASSPHRASE: ${{ secrets.GPG_PASSPHRASE }}
      SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
      SFTP_SERVER: ${{ secrets.SFTP_SERVER }}
      SFTP_USERNAME: ${{ secrets.SFTP_USERNAME }}
      SFTP_TARGET_DIR: ${{ secrets.DEB_REPO }}
```

Make it `workflow_call` as well and call it from your release workflow to publish every release
automatically.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `tag` | (required) | Release tag in the calling repository whose packages to publish. |
| `pattern` | `*.deb` | Glob of the release assets to publish. |
| `codename` | `stable` | Distribution codename (`dists/<codename>/`). |
| `suite` | `codename` | Distribution suite. |
| `component` | `main` | Component. |
| `architectures` | `amd64 arm64` | Architectures to index. |
| `origin` | the repository's name | `Origin:` in `Release`. |
| `label` | `origin` | `Label:` in `Release`. |
| `description` | `origin` | `Description:` in `Release`. |
| `dry_run` | `false` | Do everything except the upload; print what it would change. |
| `public_key` | `keys/gesslar.dev.asc` | Path in gesslar/Maint of the public key the signing key must match. |
| `lock_dir` | `<target>.publish-lock` | Where on the server to hold the publish lock: a dedicated path the workflow creates and deletes, not an existing folder. A stale folder is removed only if it holds the workflow's `owner` file or is empty. |

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `GPG_PRIVATE_KEY` | ✅ | Armored private key that signs `Release`. |
| `GPG_PASSPHRASE` | ✅ | Its passphrase. |
| `SSH_PRIVATE_KEY` | ✅ | Private key for the server. |
| `SFTP_SERVER` | ✅ | Hostname of the server. |
| `SFTP_USERNAME` | ✅ | SSH username. |
| `SFTP_TARGET_DIR` | ✅ | The repository's directory on the server, holding `pool/` and `dists/` (relative to the login's home, or absolute). |
| `SSH_KNOWN_HOSTS` | | The server's `known_hosts` line(s). Without it the host key comes from `ssh-keyscan` on each run, unchecked (a warning says so). |
