# Docker Guide

## Overview

This project uses two Docker configurations:

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Local development |
| `DOCKERFILE` | Production deployment |

## Development Commands

### Start the container

```bash
docker compose up -d
```

### Stop the container

```bash
docker compose down
```

### View logs

```bash
docker compose logs -f
```

### Restart the container

```bash
docker compose restart
```

### Rebuild after changes to docker-compose.yml

```bash
docker compose up -d --build
```

## How It Works

### Development (docker-compose.yml)

- Mounts `./data` folder to `/data` in the container
- Changes to local files are reflected immediately
- Dependencies install automatically on startup
- Access at `http://localhost:1880`

### Production (DOCKERFILE)

- Copies flows, settings, and package.json into the image
- Installs dependencies at build time
- No volume mounting - files are baked into the image

## Building for Production

```bash
docker build -t parat-bridge .
```

```bash
docker run -p 1880:1880 parat-bridge
```

## Keeping Configurations in Sync

When modifying `docker-compose.yml`, ensure the same changes are made to `DOCKERFILE` if applicable (e.g., Node-RED version updates).

Current Node-RED version: `4.1.4-22`
