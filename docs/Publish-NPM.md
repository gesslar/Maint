# Publish NPM

Add this job under `jobs` in your existing workflow. Replace `CreateGitHubRelease`
with your release job ID. If that job sometimes succeeds without creating a
release, use its release output to gate this job with `if`.

```yaml
jobs:
  PublishNPM:
    needs: CreateGitHubRelease
    uses: gesslar/Maint/.github/workflows/PublishNPM.yaml@main
    permissions:
      contents: read
      id-token: write
```

The workflow checks out the caller's commit. Commit the intended version in the
root `package.json` before triggering the workflow. Changes made only in an earlier
job's workspace won't carry over. The caller handles quality checks, tags and
GitHub releases.

## Authentication

The workflow publishes with npm [Trusted Publishing](https://docs.npmjs.com/trusted-publishers),
with an npm token, or with both.

### Trusted Publishing

No secret is stored. npm accepts a short-lived OIDC token that GitHub issues to the run.

1. Grant `id-token: write` on the calling job, as in the example above.
2. On npmjs.com, open the package's **Settings → Trusted Publisher**, choose GitHub
   Actions, and enter your repository and the filename of **your** workflow, the one
   containing the `uses:` line (for example `Release.yaml`). npm validates the calling
   workflow, so `PublishNPM.yaml` is never the name to register.

The package's `repository.url` in `package.json` has to match the GitHub repository.
Public packages published from public repositories get provenance attestations
automatically.

### Token

Pass an npm token when Trusted Publishing isn't set up, or alongside it:

```yaml
    secrets:
      NPM_GITHUB_CD_ACCESS_TOKEN: ${{ secrets.NPM_GITHUB_CD_ACCESS_TOKEN }}
```

The token is used when the calling job has no `id-token: write`. When both are
present, npm tries the OIDC exchange first and falls back to the token. That covers a
package's first publish, which happens before a trusted publisher can be registered
for it. With neither, the publish job fails and says so.

The run's summary page says which way each release was published. When a release
falls back to the token, or fails because npm turned the Trusted Publishing request
down, the summary shows npm's reason and links to the package's access page with the
repository and workflow filename to register.

## How it publishes

Two jobs run:

1. **PackageNPM** checks the version against npm, installs dependencies, and builds the
   tarball with your package manager. It holds no npm credentials.
2. **PublishNPM** downloads that tarball and publishes it with public access on
   Node.js 24. It never checks out or runs your code.

It skips versions already on npm and compares new versions with the latest published
version. When the version is skipped, nothing is installed or packed.

`prepublishOnly`, `prepack` and `prepare` scripts run in the packaging job.
`publish` and `postpublish` scripts don't run.

## Package manager and Node.js

The optional `package_manager` input
defaults to `auto`, which selects pnpm for `packageManager: "pnpm@x.y.z"` and npm
otherwise. The repository variable `PACKAGE_MANAGER` overrides the input.

For a documentation or stub package, you can omit `engines.node` and the npm
lockfile. The packaging job uses the latest Node.js LTS when `engines.node` is absent.
It runs `npm ci` only when the repository root contains `package-lock.json` or
`npm-shrinkwrap.json`. Without either file, it skips npm caching and dependency
installation. pnpm still uses `pnpm install --frozen-lockfile`.
