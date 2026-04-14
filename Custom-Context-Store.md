# Custom Context Store

## Overview

Parat-Bridge uses a custom Node-RED context store located at `data/custom-scripts/context-store/`. It replaces the default in-memory store with one that automatically persists selected data to disk, so the bridge survives container restarts without any extra code in the flow nodes.

## File structure

plaintext

context-store/
├── index.js           Entry point — implements the Node-RED Context Store API
└── handlers/
    ├── memory.js      In-memory read/write (nested dot-path traversal)
    ├── files.js       Binary file storage (disk-only, no memory)
    ├── persist.js     Queue + connection persistence (atomic writes)
    └── loader.js      Startup loader (pre-loads connections + queue from disk)


## How data is routed

| Key pattern | Memory | Disk | Write method |
| --- | --- |--- |--- |
| `parat_bridge.connections.<name>.*` | Yes | `connections/<name>.json` | Atomic |
| `parat_bridge.connections` | Yes | All `connections/*.json + stale cleanup` | Atomic |
| `parat_bridge.queue*` | Yes | `queue.json` | Atomic |
| `parat_bridge` | Yes | Both queue + all connections | Atomic |
| files.<filename> | No | `files/<filename>` | Standard |
| Anything else | Yes | No | — |

## Disk locations

All persisted data lives under `data/bridge-files/`:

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