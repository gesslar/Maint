# Publish NPM

Add this job under `jobs` in your existing workflow. Replace `CreateGitHubRelease`
with your release job ID. If that job sometimes succeeds without creating a
release, use its release output to gate this job with `if`.

```yaml
jobs:
  PublishNPM:
    needs: CreateGitHubRelease
    uses: gesslar/Maint/.github/workflows/PublishNPM.yaml@main
    secrets:
      NPM_GITHUB_CD_ACCESS_TOKEN: ${{ secrets.NPM_GITHUB_CD_ACCESS_TOKEN }}
```

The workflow checks out the caller's commit. Commit the intended version in the
root `package.json` before triggering the workflow. Changes made only in an earlier
job's workspace won't carry over. The caller handles quality checks, tags and
GitHub releases.

The optional `package_manager` input
defaults to `auto`, which selects pnpm for `packageManager: "pnpm@x.y.z"` and npm
otherwise. The repository variable `PACKAGE_MANAGER` overrides the input.

For a documentation or stub package, you can omit `engines.node` and the npm
lockfile. The workflow uses the latest Node.js LTS when `engines.node` is absent.
It runs `npm ci` only when the repository root contains `package-lock.json` or
`npm-shrinkwrap.json`. Without either file, it skips npm caching and dependency
installation. pnpm still uses `pnpm install --frozen-lockfile`.

The workflow checks the package version against npm and
publishes with public access using the supplied npm token. It skips versions
already on npm and compares new versions with the latest published version.
