## Overview
Parat-Bridge acts as a real-time relay between two disaster management systems. It continuously polls both systems for new entries and forwards them across — Rayvn→WaSOS and WaSOS→Rayvn — through the same pipeline in both directions.

## Connections
A connection is a pairing between a Rayvn instance and a WaSOS instance. It is created when credentials for both systems are entered and validated via the Configure Connection page (`/dashboard/Index`).

Each connection stores:
- The two connected clients (Rayvn + WaSOS)
- A `master_log` of all entries that have passed through
- Whether the connection is currently `active`

Connections are persisted to disk by the custom context store, so they survive container restarts.

## Polling

The bridge polls both systems every 3 seconds. For each active connection the polling cycle works like this:

1. **Fetch** - call the system API's to get new entries
2. **Normalize** - convert raw response into a standard Parat-Bridge entry format
3. **Filter** - discard entries that are stale, already transferred, or would cause loop
4. **Enqueue** - push valid entries onto the queue for delivery


## Queue

The queue manages delivery to the target system:

- One entry per connection
- On success, the entry is removed from the queue and logged to `master_log`
- On a failure, the entry is retried up to 10 times
- After 10 retries, all queued entries for that connection are dropped, and a failure notification is sent to the source system
- If a connection drops mid-send, in-flight connections are re-queued automatically

This ensures orderly delivery without overwhelming either system, and prevents a slow or failing connection from blocking others.

## Related Pages

- [First Time Setup](first-time-setup)
- [Environment Configuration](environment-configuration)
- [Parat-Bridge Global Variables](Parat‐Bridge-Global-Variables)
- [Error Handling](error-handling)