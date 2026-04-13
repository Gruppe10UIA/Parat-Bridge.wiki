# Dependencies

## Overview

Dependencies are managed via Node-RED's built-in Palette Manager. The Docker container automatically installs packages on startup based on `data/package.json`.

## Current Packages

| Package | Purpose |
| --- | --- |
| `flowfuse/node-red-dashboard` | Dashboard UI nodes |
| `node-red-contrib-flow-manager` | Organizes flows into separate files |
| `node-red-contrib-uibuilder` | Custom UI builder |

> **Note:** Update this table when new dependencies are merged into the `development` branch.

## npm Packages(manual, data/package.json only):

| Package | Purpose |
| --- | --- |
| `node-fetch` | HTTP requests in function nodes |
| `sharp` | Image/video processing |
| `write-file-atomic` | Atomic file writes for the context store |

## Adding a Dependency

1. Open Node-RED at `http://localhost:1880`
2. Go to **Menu** (top right) → **Manage palette**
3. Click the **Install** tab
4. Search for the package and click **Install**

The package will be added to `data/package.json` automatically.

> **Production note:** If the dependency is needed in production, ensure it is also accounted for in the `DOCKERFILE`. See the [Docker Guide](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/docker-guide) for more details.

## Updating a Dependency

1. Go to **Menu** → **Manage palette**
2. Click the **Nodes** tab
3. Find the package and click **Update** if available

## Removing a Dependency

1. Go to **Menu** → **Manage palette**
2. Click the **Nodes** tab
3. Find the package and click **Remove**

## Notes

- Changes made via Palette Manager are saved to `data/package.json`
- Check [npmjs.com](https://www.npmjs.com/) for available Node-RED packages (search for `node-red-contrib-`)

## Related Pages

- [Docker Guide](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/docker-guide)
- [Environment Configuration](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/environment-configuration)
- [Included Files and Directories](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/included-files-and-directories)