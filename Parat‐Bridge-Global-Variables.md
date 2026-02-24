# Parat-Bridge Global Variables

Overview of all global context variables used in Parat-Bridge.

---

## Configuration Variables

### `rayvn_url`

| Property | Value |
| --- | --- |
| Type | `string` |
| Set by | **set client base urls** (Parat-Bridge tab) |
| Default | `https://api.rayvn.global` |

Base URL for the Rayvn API. Set automatically on startup.

---

### `wasos_url`

| Property | Value |
| --- | --- |
| Type | `string` |
| Set by | **set client base urls** (Parat-Bridge tab) |
| Default | `https://dev.wasos.no` |

Base URL for the WaSOS API. Set automatically on startup.

---

### `rayvn_config`

| Property | Value |
| --- | --- |
| Type | `object` |
| Set by | **Set global rayvn variable** (Configure RAYVN subflow) |

Stores all Rayvn connection settings. Set after the user submits credentials through the GUI.
```
{
  "api_key": "string - Bearer token for Rayvn API",
  "log_name": "string - Name of the selected Rayvn log",
  "log_id": "string - ID of the selected Rayvn log (resolved from log_name)"
}
```

**Accessed by:**
- RAYVN polling (Verify config, Build Rayvn Entry Request)
- POST to RAYVN log (Format header and url)
- Create Initial master_log (Set headers and url)

---

### `wasos_config`

| Property | Value |
| --- | --- |
| Type | `object` |
| Set by | **Set wasos_config** (Configure WaSOS subflow) |

Stores all WaSOS connection settings. Set after login response is received.
```
{
  "username": "string - WaSOS username",
  "user_id": "string - WaSOS profile ID",
  "chatroom_name": "string - Name of the WaSOS chatroom",
  "api": {
    "key": "string - API key (nonce from login response)",
    "expires": "string - Token expiry time"
  },
  "group": "array - User's WaSOS groups"
}
```

**Accessed using dot notation:**
- `wasos_config.api.key` - API key for request headers
- `wasos_config.chatroom_name` - Chatroom name for URL building

**Accessed by:**
- WaSOS polling (verify config, Headers function)
- POST to Wasos chat (Format header and url)

---

## Runtime Variables

### `master_log`

| Property | Value |
| --- | --- |
| Type | `array` |
| Set by | **Set Initial master_log** (Create Initial master_log subflow) |
| Updated by | **append new entries** (Append entries to masterLog subflow) |

Array of all synced log entries in Bridge format. Initialized with existing Rayvn entries on first configuration, then appended to as new entries arrive from either client.

Each entry in the array:
```
{
  "id": "string - Unique entry ID",
  "text": "string - Entry content",
  "timeCreated": "number - Unix timestamp (milliseconds)",
  "loggedByFullName": "string - Author name",
  "client": "string - Source client ('rayvn' or 'wasos')"
}
```

---

### `last_rayvn_timestamp`

| Property | Value |
| --- | --- |
| Type | `number` (Unix timestamp in milliseconds) |
| Set by | **Set newest timestamp** (Create Initial master_log subflow) |
| Updated by | **Update newest timestamp** (Append entries to masterLog subflow) |

Timestamp of the most recent Rayvn entry that has been processed. Used by **Filter by time** in the Filter rayvn entries subflow to only fetch entries newer than this value.

---

### `last_wasos_timestamp`

| Property | Value |
| --- | --- |
| Type | `number` (Unix timestamp in milliseconds) |
| Set by | **Set newest timestamp** (Create Initial master_log Object) |
| Updated by | **Update newest timestamp** (Append entries to master_log Object) |

Timestamp of the most recent WaSOS message that has been processed. Used by **Filter by time** in the Filter Wasos entries subflow to only fetch messages newer than this value.

---

### `pollRayvn`

| Property | Value |
| --- | --- |
| Type | `boolean` |
| Set by | **Rayvn polling toggle** (testing environment tab) |

Controls whether RAYVN polling is active. Checked by a switch node in the RAYVN polling subflow before each poll cycle. When `false`, polling injects are blocked.

---

### `pollWasos`

| Property | Value |
| --- | --- |
| Type | `boolean` |
| Set by | **Wasos polling toggle** (testing environment tab) |

Controls whether WaSOS polling is active. Checked by a switch node in the WaSOS polling subflow before each poll cycle. When `false`, polling injects are blocked.

---

## Variable Lifecycle
```
Startup
  └─> rayvn_url, wasos_url set automatically

User submits GUI form
  ├─> rayvn_config set (after log ID is resolved)
  └─> wasos_config set (after login response)

Both configured (join node passes)
  └─> Create Initial master_log
        ├─> master_log initialized with existing Rayvn entries
        ├─> last_rayvn_timestamp set to newest entry
        └─> last_wasos_timestamp set to newest entry

Polling enabled (pollRayvn / pollWasos = true)
  ├─> New entries filtered, converted, appended to master_log
  ├─> last_rayvn_timestamp updated on new Rayvn entries
  └─> last_wasos_timestamp updated on new WaSOS entries
```

## Related Pages

- [Environment Configuration](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/environment-configuration)
- [Error Handling](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/error-handling)
- [Included Files and Directories](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/included-files-and-directories)