# First Time Setup

## Prerequisites

- [Docker Desktop](https://docs.docker.com/desktop/) installed and running
- Git installed

## Setup Steps

### 1. Clone the repository
```
git clone https://github.com/Gruppe10UIA/Parat-Bridge.git
cd Parat-Bridge
```

### 2. Start the container
```
docker compose up -d
```

This will:
- Pull the Node-RED image (if not already downloaded)
- Install all npm dependencies automatically
- Start the Node-RED server

### 3. Access Node-RED

Open your browser and go to:
```
http://localhost:1880
```

You should see the Node-RED editor with the project flows loaded.

### 4. Configure Credentials

After accessing Node-RED, configure credentials for the systems you want to bridge:

1. Open the **Parat-Bridge** tab in Node-RED
2. Fill in your **Rayvn API** credentials
3. Fill in your **WaSOS** username, password, and chatroom name
4. Click **Submit** to authenticate and start the bridge

## Stopping the Container
```
docker compose down
```

## Error Monitor

An error monitor dashboard is available at `http://localhost:1880/dashboard/page3`.  
It displays the last 10 errors in real-time and sends alerts to both connected systems
when a connection failure persists for 5 or more consecutive attempts.

## Next Steps

- See [Git Workflow](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/git-workflow) for branch and commit guidelines
- See [Docker Guide](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/docker-guide) for more Docker commands
- See [Project Structure](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/included-files-and-directories) to understand how the flows work