# Logomaker Deployment & Release Process

This document explains the deployment and release process for the Logomaker application, covering both the web application deployment to GitHub Pages and the Electron application releases.

## Overview

Logomaker has two primary deployment workflows:

1. **GitHub Pages Deployment** - Deploys the web application automatically when code is pushed to `master`
2. **Electron App Release** - Creates desktop application installers for Windows, macOS, and Linux

## GitHub Pages Deployment

The GitHub Pages deployment is handled by the `deploy-gh-pages.yml` workflow file.

### Trigger Methods:
- **Automatic**: Runs whenever code is pushed to the `master` branch
- **Manual**: Can be triggered from the Actions tab in GitHub

### Workflow File:
See the complete workflow in: [.github/workflows/deploy-gh-pages.yml](deploy-gh-pages.yml)

## Electron App Release

Desktop builds for Windows, macOS, and Linux are handled by [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml):

1. **Tag Trigger (`v*`)**: Pushing a semver tag (such as `v0.1.6` created locally via `npm run release` and `git push --follow-tags`) validates the tag, creates the GitHub Release once if absent, and builds/uploads installers sequentially across macOS, Linux, and Windows.
2. **Manual Dispatch (`workflow_dispatch`)**: Running **Bump Version, Build & Release Electron App** from the Actions tab bumps `package.json` and `CHANGELOG.md` via `standard-version` (`patch`, `minor`, or `major`), pushes the commit and `v*` tag, creates the GitHub Release, and builds/uploads installers from that newly created tag. Regular pushes to `master` deploy GitHub Pages only and do not trigger Electron release builds.

## Build Process

The build process for both web and desktop applications is handled by `build.js`, which supports two different build targets:

1. **deploy**: For GitHub Pages deployment
   - Output directory: `./dist/github-pages/`
   - Fonts are referenced by URL (not embedded)
   - Includes all necessary font files
   - Uses `index.template.html`

2. **portable**: For Electron application
   - Output directory: `./dist/portable/`
   - Fonts are Base64 embedded
   - Uses `index-portable.template.html`

See the complete build script in: [scripts/build.js](build.js)

## Release Process

### Semantic Versioning

The project uses `standard-version` for semantic versioning with the following npm scripts:

```bash
# For standard releases (auto-increments version based on commit types)
npm run release

# For first release
npm run release:first

# For dry run
npm run release:dryrun
```

### Package Configuration

The Electron application build configuration is defined in `package.json` under the `build` field:

```json
"build": {
    "appId": "agency.manic.logomaker",
    "productName": "Logomaker",
    "directories": {
        "output": "release/",
        "buildResources": "assets"
    },
    "files": [
        "dist/portable/**/*",
        "electron.js",
        "preload.js",
        "node_modules/electron-updater/**/*",
        "node_modules/electron-log/**/*"
    ],
    "win": {
        "target": "nsis",
        "icon": "assets/icon.ico"
    },
    "mac": {
        "target": "dmg",
        "category": "public.app-category.graphics-design",
        "icon": "assets/icon.icns"
    },
    "linux": {
        "target": "AppImage",
        "category": "Graphics",
        "icon": "assets/icons"
    },
    "publish": {
        "provider": "github",
        "owner": "manicinc",
        "repo": "logomaker"
    }
}
```

See the complete package configuration in: [package.json](package.json)