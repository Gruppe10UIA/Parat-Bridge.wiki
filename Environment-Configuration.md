# Environment Configuration

## Overview

This project uses minimal configuration. Settings are kept simple to reduce complexity.

## Settings.js

Located at `data/settings.js`, this file configures the Node-RED runtime.

For available options, see the [Node-RED Settings Documentation](https://nodered.org/docs/user-guide/runtime/settings-file).

## Current Settings

| Setting | Value | Purpose |
| --- | --- | --- |
| `functionExternalModules` | `true` | Allows functions to `require()` npm packages |
| `http://localhost:1880/dashboard/Index` | Configure connection — enter Rayvn and WaSOS credentials |
| `http://localhost:1880/dashboard/page3` | Error Monitor — displays the last 10 errors in real-time |
| `http://localhost:1880/dashboard/test` | Test page — toggle polling for main, WaSOS, and Rayvn, and set a test time |



## Environment Variables

This project does not use persisted environment variables. Any environment configuration is set during runtime and not stored in the repository.

## Available Endpoints

| URL | Description |
| --- | --- |
| `http://localhost:1880` | Node-RED editor |
| `http://localhost:1880/dashboard/Index` | Configure connection — enter Rayvn and WaSOS credentials |
| `http://localhost:1880/dashboard/page3` | Error Monitor — displays the last 10 errors in real-time |
| `http://localhost:1880/dashboard/test` | Test page — toggle polling for main, WaSOS, and Rayvn, and set a test time |

## Port Configuration

The default port is `1880`, configured in `docker-compose.yml` for development. It can be changed there if needed.

## Credentials

Credentials for Rayvn and WaSOS are entered at runtime via the **Configure connection** page (`/dashboard/Index`) and are not stored in the repository. Each team member uses their own credentials for the respective systems.

> **Note:** Credentials must be re-entered if the container is restarted and global variables are cleared.

## Related Pages

- [First Time Setup](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/first-time-setup)
- [Docker Guide](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/docker-guide)
- [Parat-Bridge Global Variables](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/Parat%E2%80%90Bridge-Global-Variables)