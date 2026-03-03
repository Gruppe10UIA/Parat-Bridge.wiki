# Error Handling

## Overview

Parat-Bridge includes a built-in error monitoring system that tracks connection failures
between Rayvn and WaSOS in real-time and alerts both systems when persistent failures
are detected.

## Error Monitor Dashboard

The error monitor is accessible at `http://localhost:1880/dashboard/page3`.

It displays the last 10 errors in real-time, giving a quick overview of recent
connection issues without needing to dig into Node-RED logs.

## Automatic Alerts

When a connection failure is detected, the system sends alerts at the following thresholds:

- **5 consecutive failures** — first alert sent to both Rayvn and WaSOS
- **Every 10 failures after that** (i.e. at 15, 25, 35...) — a new alert is sent

> **Note:** These thresholds are subject to change as the error handling system is still being developed.

No automatic retry, restart, or fallback behaviour is triggered — alerts are
informational and manual intervention is required to resolve the underlying issue.
## Checking Logs

For more detailed error information beyond the dashboard, use Docker logs:
```
docker compose logs -f
```

This streams the full Node-RED runtime output, including any errors thrown by flows.

## General Troubleshooting Steps

If you encounter errors, work through the following:

1. **Check the Error Monitor** at `http://localhost:1880/dashboard/page3` for the most recent errors
2. **Check Docker logs** with `docker compose logs -f` for detailed output
3. **Verify credentials** — re-enter Rayvn and WaSOS credentials at `http://localhost:1880/dashboard/Index` if the container was restarted
4. **Restart the container** if the issue persists:
```
docker compose down
docker compose up -d
```
5. **Check Node-RED debug panel** — open the Node-RED editor at `http://localhost:1880` and inspect the debug sidebar for flow-level errors

## Known API Issues
- **WaSOS login returns HTTP 415** — the WaSOS API requires a `Content-Type: application/json` header on all login requests. Omitting it will result in a 415 Unsupported Media Type error regardless of credentials.

## Related Pages

- [Environment Configuration](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/environment-configuration)
- [Docker Guide](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/docker-guide)
- [First Time Setup](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/first-time-setup)