# Release Starlight

Builds a **Starlight** (Astro) documentation site and deploys it to a remote server via
**rsync over SSH**. Intended for push to `main`, PR merge, or manual dispatch.

## What it does

1. Reads the required Node version from `package.json`.
2. `npm ci` + `npm run build` in your docs directory (with `NODE_ENV=production`).
3. Connects over SSH and `rsync -avz --delete`s the built `dist/` directory to your server.

This is identical to [Release Docusaurus](Release-Docusaurus.md) except Starlight emits `dist/` rather than `build/`.

## Requirements

- A Starlight project directory (default `docs`) whose `package.json` declares `engines.node`
  and a `build` script (run as `npm run build`), with a lockfile for `npm ci`.
- Deployment secrets configured on the repo (see below).

## Simplest example

```yaml
# .github/workflows/Docs.yaml
name: Deploy Docs

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy-docs:
    uses: gesslar/Maint/.github/workflows/ReleaseStarlight.yaml@main
    secrets: inherit
```

`secrets: inherit` forwards the four SSH/SFTP secrets. Override the project location with
`with: { docs_directory: "site" }` or the `DOCS_DIRECTORY` variable.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `docs_directory` | `docs` | Path to the Starlight project, relative to repo root. |
| `rsync_exclude` | _(none)_ | rsync exclude patterns, one per line. A matching path is neither uploaded nor deleted on the server. |

Use `rsync_exclude` for a file the server writes for itself, such as a cron job's output,
which `--delete` would otherwise remove on every deploy:

```yaml
    with:
      rsync_exclude: /data/counts.json
```

A leading `/` anchors the pattern to the top of the deployed site.

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `SSH_PRIVATE_KEY` | ✅ | Private key for the deployment server. |
| `SFTP_SERVER` | ✅ | Hostname or IP of the server. |
| `SFTP_USERNAME` | ✅ | SSH username. |
| `SFTP_TARGET_DIR` | ✅ | Absolute path on the server to deploy into. |

## Repository variable overrides

`DOCS_DIRECTORY` — overrides the `docs_directory` input.
