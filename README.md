# Saga Games organization workflows

Shared GitHub Actions workflows for the `sagagamesio` repositories. Call these from a product repo instead of copying CI or Catalyst deploy YAML.

## Node CI

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  packages: read

jobs:
  ci:
    uses: sagagamesio/.github/.github/workflows/reusable-node-ci.yml@main
```

Optional inputs: `node-version` (default `22`), `package-manager` (`npm` or `pnpm`), `working-directory`, `run-typecheck`, `run-test`, `run-build`, `github-packages-auth`.

When `github-packages-auth` is true (the default), the workflow authenticates the `@sagagamesio` scope against `https://npm.pkg.github.com` with `NODE_AUTH_TOKEN: ${{ secrets.GITHUB_TOKEN }}` so packages such as `@sagagamesio/saga-core` install cleanly.

## Catalyst deploy

Store `CATALYST_TOKEN` (from `catalyst token:generate`) and `ZOHO_CATALYST_PROJECT_ID` as repository or organization secrets, then call:

```yaml
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  packages: read

jobs:
  deploy:
    uses: sagagamesio/.github/.github/workflows/reusable-catalyst-deploy.yml@main
    with:
      environment: Development
      target: all
    secrets:
      CATALYST_TOKEN: ${{ secrets.CATALYST_TOKEN }}
      ZOHO_CATALYST_PROJECT_ID: ${{ secrets.ZOHO_CATALYST_PROJECT_ID }}
```

Optional inputs: `environment` (default `Development`), `target` (`appsail`, `slate`, `functions`, or `all`), `working-directory`, `node-version` (default `22`).

Catalyst CLI deploys AppSail, Functions, and full-project targets to Development. Promote those to Production from the Catalyst console. Slate can deploy to Production with `environment: Production` and `target: slate`.
