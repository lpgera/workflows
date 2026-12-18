# Workflows

Reusable GitHub Actions workflows for my repositories.

## CI/CD pipeline

Builds a Docker image, pushes it to `ghcr.io`, then merges Dependabot's patch and minor updates.

```yaml
name: CI/CD pipeline

on:
  push:
    branches:
      - main # the default branch of the repository
  pull_request:
    types: [opened, synchronize, reopened]
  workflow_dispatch:

jobs:
  build-and-push-image:
    uses: lpgera/workflows/.github/workflows/docker-build-push.yml@main
    permissions:
      contents: read
      packages: write
    # Optional
    with:
      platforms: linux/amd64,linux/arm64
      build-args: |
        COMMIT_SHA=${{ github.sha }}

  dependabot-auto-merge:
    needs: [build-and-push-image]
    uses: lpgera/workflows/.github/workflows/dependabot-auto-merge.yml@main
    secrets:
      # Manual setup: create a personal access token that can approve and merge pull requests, then
      # add it under Settings > Secrets and variables > Dependabot (not Actions)
      AUTO_MERGE_PERSONAL_TOKEN: ${{ secrets.AUTO_MERGE_PERSONAL_TOKEN }}
```

## Volta Node.js update

Updates the Node.js version pinned in `package.json`.

```yaml
name: Volta Node.js update

on:
  schedule:
    - cron: '0 15 * * 5'
  workflow_dispatch:

jobs:
  volta-node-update:
    uses: lpgera/workflows/.github/workflows/volta-node-update.yml@main
    permissions:
      contents: write
    # Optional
    with:
      node-version: '26'
```

## Browserslist update

Updates the browserslist database in `package-lock.json`.

```yaml
name: Update browserslist database

on:
  schedule:
    - cron: '0 16 * * 5'
  workflow_dispatch:

jobs:
  browserslist-update:
    # Manual setup: add this script to the root package.json
    # "browserslist-update": "npx update-browserslist-db@latest"
    uses: lpgera/workflows/.github/workflows/browserslist-update.yml@main
    permissions:
      contents: write
```
