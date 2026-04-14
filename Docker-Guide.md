# Docker Guide

## Overview

This project uses two Docker configurations:

| File | Purpose |
| --- | --- |
| `docker-compose.yml` | Local development |
| `DOCKERFILE` | Production deployment |

## Development Commands

### Start the container
```
docker compose up -d
```

### Stop the container
```
docker compose down
```

### View logs
```
docker compose logs -f
```

### Restart the container
```
docker compose restart
```

### Rebuild after changes to docker-compose.yml
```
docker compose up -d --build
```

## How It Works

### Development (docker-compose.yml)
- Mounts `./data` folder to `/data` in the container
- Changes to local files are reflected immediately
- Runs `npm install && npm prune` on every startup to keep packages in sync with `data/package.json`
- Access at `http://localhost:1880`


### Production (DOCKERFILE)
- Copies flows, settings, and package.json into the image
- Installs dependencies at build time
- No volume mounting — files are baked into the image
- Installs `ffmpeg` via `apk` before running Node-RED

## Building for Production
```
docker build -t parat-bridge .
docker run -p 1880:1880 parat-bridge
```

### View production logs
```
docker logs <container-name>
```

## Keeping Configurations in Sync

When modifying `docker-compose.yml`, ensure the same changes are reflected in `DOCKERFILE` where applicable (e.g., Node-RED version updates).

Current Node-RED version: `4.1.4-22`

## Related Pages

- [First Time Setup](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/first-time-setup)
- [Environment Configuration](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/environment-configuration)
- [Dependencies](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/dependencies)