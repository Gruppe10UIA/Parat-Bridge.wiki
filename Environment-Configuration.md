# Environment Configuration

## Overview

This project uses minimal configuration. Settings are kept simple to reduce complexity.

## Settings.js

Located at `data/settings.js`, this file configures the Node-RED runtime.

For available options, see the [Node-RED Settings Documentation](https://nodered.org/docs/user-guide/runtime/settings-file).

## Environment Variables

This project does not use persisted environment variables. Any environment configuration is set during runtime and not stored in the repository.

## Port Configuration

| Service | Port | Description |
|---------|------|-------------|
| Node-RED | 1880 | Web editor and runtime |

The port is configured in `docker-compose.yml` for development and can be changed there if needed.