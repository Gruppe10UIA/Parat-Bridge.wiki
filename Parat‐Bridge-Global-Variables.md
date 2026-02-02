# Parat-Bridge Global Variables

This document lists all global context variables used in the Parat-Bridge flow and explains what each one means.

---

## Configuration Variables

### `rayvnConfig`
**Type:** `Object`

Configuration for the Rayvn API connection.

```json
{
  "apiKey": "JWT Bearer token for Rayvn authentication",
  "logName": "Name of the Rayvn log to use"
}
```

---

### `wasosConfig`
**Type:** `Object`

Configuration for the WaSOS connection (password excluded).

```json
{
  "username": "WaSOS username",
  "chatroom": "WaSOS chatroom identifier"
}
```

---

### `temp_password`
**Type:** `String | null`

Temporarily stores the WaSOS password during login. Deleted immediately after successful authentication.

---

## Authentication & Connection Variables

### `wasos_url`
**Type:** `String`

Base URL for the WaSOS API.

**Example:** `"https://dev.wasos.no"`

---

### `wasos_apikey`
**Type:** `String`

API key (nonce) returned by WaSOS after successful login. Used for authenticating API requests.

---

### `wasosChatroomUrl`
**Type:** `String`

Complete URL for accessing the configured WaSOS chatroom's messages.

**Example:** `"https://dev.wasos.no/api/chat/messages/46204-Rayvn"`

---

### `wasosChatroomName`
**Type:** `String`

The name/identifier of the configured WaSOS chatroom.

**Example:** `"46204-Rayvn"`

---

### `rayvnLogId`
**Type:** `String` (UUID)

The unique identifier of the resolved Rayvn log.

**Example:** `"b3fa9fa6-a7dd-47c7-ab18-16d4ba1ae987"`

---

## Message Tracking Variables

### `lastForwardedId_{roomId}`
**Type:** `String`

Tracks the ID of the last WaSOS message that was forwarded to Rayvn. The `{roomId}` is replaced with the actual WaSOS room UUID.

**Purpose:** Prevents re-forwarding old messages and replaying chat history.

**Example variable name:** `lastForwardedId_6e74b066-a505-49bc-54bc-727401c3e2c7`

---

### `lastForwardedRayvnEntry_{logId}`
**Type:** `String`

Tracks the ID of the last Rayvn entry that was forwarded to WaSOS. The `{logId}` is replaced with the actual Rayvn log UUID.

**Purpose:** Prevents re-forwarding old entries and replaying log history.

**Example variable name:** `lastForwardedRayvnEntry_b3fa9fa6-a7dd-47c7-ab18-16d4ba1ae987`

---

## Variable Summary

| Variable | What It Stores |
|----------|----------------|
| `rayvnConfig` | Rayvn API key and log name |
| `wasosConfig` | WaSOS username and chatroom name |
| `temp_password` | WaSOS password (temporary, deleted after use) |
| `wasos_url` | WaSOS API base URL |
| `wasos_apikey` | WaSOS authentication token |
| `wasosChatroomUrl` | Full URL to WaSOS chatroom API endpoint |
| `wasosChatroomName` | WaSOS chatroom identifier |
| `rayvnLogId` | UUID of the Rayvn log being used |
| `lastForwardedId_{roomId}` | Last WaSOS message ID forwarded (per room) |
| `lastForwardedRayvnEntry_{logId}` | Last Rayvn entry ID forwarded (per log) |

---

**Note:** All variables are stored in Node-RED's global context and are accessible across all flows. Data is lost on restart unless persistence is configured.
