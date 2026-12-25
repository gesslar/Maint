# Release

Publishes a Node.js package to **npm** and creates a matching **GitHub Release** when a PR
is merged. This is the standard CD pipeline for npm packages.
If your workflow already creates a GitHub release, use [Publish NPM](Publish-NPM.md) directly.

## What it does

On a merged PR into `main`:

1. **Waits** for the quality check (default `Quality / Quality`) to pass — see [Overview](README.md).
2. **Determines the version** via
   [`gesslar/new-version-questionmark`](https://github.com/gesslar/new-version-questionmark).
   If `package.json`'s version didn't change, everything below is skipped.
3. **Creates and pushes a git tag** `vX.Y.Z` (skipped if it already exists).
4. **Creates a GitHub Release** with auto-generated notes and the `npm pack` tarball attached.
5. **Publishes to npm** — but only if that exact version isn't already published and is
   greater than the current latest.

## Requirements

- `package.json` with `engines.node`, a valid `version`, and `lint`/`test` scripts (for the
  paired Quality workflow).
- A way to authenticate with npm: [Trusted Publishing](#npm-authentication), an npm
  token stored as the repository secret **`NPM_GITHUB_CD_ACCESS_TOKEN`**, or both.

## Simplest example

```yaml
# .github/workflows/Release.yaml
name: Release

on:
  pull_request:
    types: [closed]
    branches: [main]

jobs:
  Release:
    if: ${{ github.event.pull_request.merged == true }}
    uses: gesslar/Maint/.github/workflows/Release.yaml@main
    secrets: inherit
    permissions:
      contents: write
      id-token: write
```

`id-token: write` lets the publish job use Trusted Publishing, and `secrets: inherit` passes
`NPM_GITHUB_CD_ACCESS_TOKEN` through if you have one. Pair this with a [Quality](Quality.md)
workflow whose job is named `Quality`. **To release: bump the version in your PR and merge it.**

## npm authentication

**Trusted Publishing** needs no stored secret. Keep `id-token: write` on the job as above,
then on npmjs.com open the package's **Settings → Trusted Publisher**, choose GitHub
Actions, and enter your repository and the filename of **your** workflow file (here,
`Release.yaml`). npm validates the calling workflow, so that is the name to register.

**A token** works without any of that: leave `id-token: write` off and set
`NPM_GITHUB_CD_ACCESS_TOKEN`. With both in place, npm tries Trusted Publishing first and
falls back to the token, which covers a package's first publish.

[Publish NPM](Publish-NPM.md) has the details, including which lifecycle scripts run.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `package_manager` | `auto` | `auto`, `npm`, or `pnpm`. |
| `quality_check` | `Quality / Quality` | Composite check name to wait for. `""` disables the gate. |
| `git_user_name` | `github-actions` | Git identity for the tag. |
| `git_user_email` | `github-actions@github.com` | Git identity for the tag. |

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `NPM_GITHUB_CD_ACCESS_TOKEN` | | npm auth token. Needed only when not using Trusted Publishing, or as its fallback. |

## Repository variable overrides

`PACKAGE_MANAGER`, `QUALITY_CHECK`, `GIT_USER_NAME`, `GIT_USER_EMAIL`.

## Choosing a Release workflow

| Use | Workflow |
| --- | --- |
| npm package | **Release** (this page) |
| JavaScript GitHub Action with committed `dist/` | [Release Action](Release-Action.md) |
| Just a tag + release, any ecosystem, optional artefacts | [Release Only](Release-Only.md) |
| VS Code extension | [Release Market](Release-Market.md) |
| Mudlet package | [Release Mudlet](Release-Mudlet.md) |
