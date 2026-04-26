# eas-workflows

Reusable GitHub Actions workflows for [EAS (Expo Application Services)](https://expo.dev/eas). Mix and match per repo.

## Workflows

| Workflow | What it does | Key inputs |
|---|---|---|
| `update.yml` | OTA push via EAS Update (no build credits) | `platform`, `branch_override`, `auto_route_production` |
| `build.yml` | Native build via EAS Build | `profile`, `platform`, `auto_submit` |
| `submit.yml` | Submit an existing build to the App Store / Play Store | `platform`, `build_id` |
| `channel-edit.yml` | Re-route an EAS channel to a branch | `channel`, `branch` |

## Usage

### OTA update on every branch push (most common)

```yaml
# .github/workflows/eas-update.yml
name: EAS Update
on:
  push:
    branches: ['**']

jobs:
  update:
    uses: joshuapointer/eas-workflows/.github/workflows/update.yml@main
    with:
      platform: all
    secrets:
      EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
```

### Build preview on push to `preview` branch

```yaml
jobs:
  build:
    if: github.ref_name == 'preview'
    uses: joshuapointer/eas-workflows/.github/workflows/build.yml@main
    with:
      profile: preview
      platform: all
    secrets:
      EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
```

### Build + auto-submit production on tag push

```yaml
on:
  push:
    tags: ['v*']

jobs:
  release:
    uses: joshuapointer/eas-workflows/.github/workflows/build.yml@main
    with:
      profile: production
      platform: all
      auto_submit: true
    secrets:
      EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
```

### iOS-only OTA update

```yaml
jobs:
  update-ios:
    uses: joshuapointer/eas-workflows/.github/workflows/update.yml@main
    with:
      platform: ios
    secrets:
      EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
```

### Manually reroute a channel (via GitHub UI or API)

`channel-edit.yml` also has a `workflow_dispatch` trigger — go to **Actions → EAS Channel Edit → Run workflow** in any repo that calls it, or call it from another workflow:

```yaml
jobs:
  route:
    uses: joshuapointer/eas-workflows/.github/workflows/channel-edit.yml@main
    with:
      channel: development
      branch: my-feature-branch
    secrets:
      EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
```

## Prerequisites

Each calling repo needs:
- `EXPO_TOKEN` secret (Expo dashboard → Account Settings → Access Tokens)
- `expo-updates` installed and configured in `app.json` + `eas.json` (channels set per build profile)

## Inputs reference

### `update.yml`

| Input | Type | Default | Description |
|---|---|---|---|
| `platform` | string | `all` | `all`, `ios`, or `android` |
| `branch_override` | string | `''` | Override EAS branch name (defaults to git ref) |
| `message_override` | string | `''` | Override update message (defaults to commit message) |
| `auto_route_production` | boolean | `true` | Auto-point `production` channel at `main` |
| `node_version` | string | `20` | Node.js version |
| `npm_flags` | string | `''` | Extra `npm ci` flags (e.g. `--legacy-peer-deps`) |

### `build.yml`

| Input | Type | Default | Description |
|---|---|---|---|
| `profile` | string | *(required)* | `development`, `preview`, or `production` |
| `platform` | string | `all` | `all`, `ios`, or `android` |
| `auto_submit` | boolean | `false` | Submit to stores after build (production only) |
| `node_version` | string | `20` | Node.js version |
| `npm_flags` | string | `''` | Extra `npm ci` flags |

### `submit.yml`

| Input | Type | Default | Description |
|---|---|---|---|
| `platform` | string | `all` | `all`, `ios`, or `android` |
| `build_id` | string | `''` | Specific EAS build ID (defaults to latest) |
| `node_version` | string | `20` | Node.js version |
| `npm_flags` | string | `''` | Extra `npm ci` flags |

### `channel-edit.yml`

| Input | Type | Default | Description |
|---|---|---|---|
| `channel` | string | *(required)* | `development`, `preview`, or `production` |
| `branch` | string | *(required)* | EAS branch to point the channel at |
| `node_version` | string | `20` | Node.js version |
| `npm_flags` | string | `''` | Extra `npm ci` flags |
