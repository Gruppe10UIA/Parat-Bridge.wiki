# Custom Context Store

## Overview

Parat-Bridge uses a custom Node-RED context store located at `data/custom-scripts/context-store/`. It replaces the default in-memory store with one that automatically persists selected data to disk, so the bridge survives container restarts without any extra code in the flow nodes. All disk writes are synchronous and atomic, ensuring no data is lost if the container crashes mid-write.

## File structure
```
context-store/
├── index.js           Entry point — implements the Node-RED Context Store API
└── handlers/
    ├── memory.js      In-memory read/write (nested dot-path traversal)
    ├── files.js       Binary file storage (disk-only, no memory)
    ├── persist.js     Queue + connection persistence (atomic writes)
    └── loader.js      Startup loader (pre-loads connections + queue from disk)
```


## How data is routed

| Key pattern | Memory | Disk | Write method |
| --- | --- |--- |--- |
| `parat_bridge.connections.<name>.*` | Yes | `connections/<name>.json` | Atomic |
| `parat_bridge.connections` | Yes | All `connections/*.json + stale cleanup` | Atomic |
| `parat_bridge.queue.*` | Yes | `queue.json` | Atomic |
| `parat_bridge` | Yes | Both queue + all connections | Atomic |
| `files.<filename>` | No | `files/<filename>` | Standard |
| Anything else | Yes | No | — |

Atomic writes use a write-temp-then-rename strategy, meaning a file is never left in a partially written state. Either the full new value is on disk, or the previous value remains intact.

## Disk locations

```
/data/bridge-files/
├── queue.json
├── connections/
│   ├── rayvn-abc123_wasos-456.json
│   └── ...
└── files/
    ├── abc123.pdf
    └── ...
```
Directories are created automatically on startup if they don't exist.
### Startup Behavior
When Node-RED starts, the context store loads all persisted connections and queue entries from disk into memory before any flows are deployed. This means function nodes can immediately read `parat_bridge.connections` and `parat_bridge.queue` without worrying about load order or race conditions.

### Usage in Function Nodes

```
// Connections — automatically persisted to disk
global.set("parat_bridge.connections.my_conn.status", "active");
const status = global.get("parat_bridge.connections.my_conn.status");

// Queue — automatically persisted to disk
global.set("parat_bridge.queue.entry_queue", updatedArray);
const queue = global.get("parat_bridge.queue.entry_queue");

// Binary files — disk only, no memory usage
global.set("files.report.pdf", binaryBuffer);
const file = global.get("files.report.pdf"); // returns Buffer or null

// Everything else — normal in-memory, no persistence
global.set("my_temp_var", 123);
```
### Configuration

The store is registered in `data/settings.js`:
```
contextStorage: {
    default: {
        module: require("/data/custom-scripts/context-store")
    }
}
```


## Related Pages

- [Environment Configuration](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/environment-configuration)
- [Included Files and Directories](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/included-files-and-directories)
- [Parat-Bridge Global Variables](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/Parat%E2%80%90Bridge-Global-Variables)