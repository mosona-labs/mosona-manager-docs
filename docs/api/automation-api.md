# Automation API

Mosona Manager provides a scoped, Bearer-authenticated **Automation API** under `/api/v1/automation` for scripts, CI/CD pipelines, monitoring integrations, and AI agents.

> Looking for a ready-to-use CLI and AI agent integration? See the [AI Agent Skill](/docs/api/agent-skill) (`mosona-manager-skill`).

-----

## Personal API Keys

Create and manage personal API keys in the Web UI under **Security → API Keys**:

1. Choose the **team** the key will be bound to.
2. Give the key a descriptive name (1–100 characters) and select only the scopes it needs.
3. Choose an expiration policy (**90 days** by default, a custom future date/time, or no expiration).
4. Optionally restrict the key to an **IP allowlist** (1–32 IPv4/IPv6 addresses or CIDR ranges).
5. Copy the generated secret (`msk_...`) immediately — the full token is shown **only once** and stored on the Hub as a SHA-256 hash.

### Role Inheritance, Revocation, and Auditing

- **Team-bound & role-aware**: Each key inherits your **current** role in its bound team. Only team administrators (`role = 0`) can grant or exercise write scopes. If your role is downgraded, write permissions stop working immediately; if you leave or are removed from the team, the key is cascaded and invalidated.
- **Revocation & rotation**: Revoking a key immediately rejects all subsequent requests. To rotate a key without downtime, create a new key, update your automation client, and then revoke the old key.
- **Audit trail**: Key creation, updates, revocations, and every successful (`2xx`) write request made with an API key are recorded in the team's security log.

-----

## Authentication

Send the API key in the `Authorization: Bearer` header over **HTTPS** against your main Hub URL (never the public status page domain):

```bash
export MOSONA_URL="https://mosona.example.com"
export MOSONA_API_KEY="msk_your_api_key_here"

curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server"
```

All `/api/v1/automation` responses set `Cache-Control: no-store`. Missing, malformed, expired, or revoked keys return HTTP `401` with `WWW-Authenticate: Bearer` and `code: "invalid_api_key"`.

-----

## Scopes & Permissions

Read and write permissions are granted individually on each key. All paths below are prefixed with `/api/v1/automation`.

| Scope | Type | Allowed Routes |
| --- | --- | --- |
| `server:read` | Read | `GET /server`, `GET /server/:id` |
| `monitor:read` | Read | `GET /server/monitor`, `GET /server/monitor/:id`, `GET /server/monitor/:id/chart`, `GET /server/monitor/:id/realtime` |
| `category:read` | Read | `GET /category` |
| `alert:read` | Read | `GET /alert` |
| `alert:write` | Write | `PUT /alert/:id`, `DELETE /alert/:item/:id` |
| `server:create` | Write | `POST /server` |
| `server:update` | Write | `PATCH /server/:id` |
| `server:delete` | Write | `DELETE /server/:id` |

> **Intentionally excluded routes**: Session-only capabilities — including web terminal WebSockets, monitor SSE streams, API key management, category writes, SSH key management, and editing server connection credentials — are not exposed on `/api/v1/automation` and must be managed in the Web UI.

-----

## IP Allowlists & Reverse Proxies

When an API key has an IP allowlist configured (up to 32 IPv4/IPv6 addresses or CIDR blocks), requests from any other source IP return HTTP `403` (`code: "ip_not_allowed"`).

- **Direct Hub exposure**: The Hub checks the TCP connection's peer address directly.
- **Behind a reverse proxy**: Configure the trusted **proxy** addresses in the Hub environment using `API_KEY_TRUSTED_PROXY_CIDRS` (comma- or whitespace-separated IP addresses or CIDRs):

```bash
API_KEY_TRUSTED_PROXY_CIDRS=10.20.0.5/32,172.16.0.0/12
```

Configure your proxy to append its immediate client address to `X-Forwarded-For` (or replace it with the verified client IP). When a request arrives from a trusted proxy, the Hub inspects `X-Forwarded-For` from **right to left** and picks the first address outside `API_KEY_TRUSTED_PROXY_CIDRS`. If a trusted proxy forwards no valid client address, the allowlist check fails closed with HTTP `403`.

-----

## Connectivity Check

### `GET /api/ping`

Checks whether the Hub is reachable. Does **not** require authentication.

```bash
curl "${MOSONA_URL}/api/ping"
```

Response (`200 OK`, `text/plain`):

```bash
pong!
```

-----

## Servers

### List Servers — `GET /api/v1/automation/server`

- **Scope**: `server:read`
- **Description**: Lists servers in the key's team (including servers with monitoring disabled), ordered by `id DESC`, up to **50** servers per page.

**Query Parameters**

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | `int64` (positive) | No | Pagination cursor from the previous response's `data.next_cursor`. Omit for the first page. |

**Example Request**

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server?cursor=42"
```

**Example Response (`200 OK`)**

```json
{
  "code": "ok",
  "data": {
    "servers": [
      {
        "id": 41,
        "name": "Production EU",
        "type": 2,
        "category": 1,
        "allow_monitor": true
      }
    ],
    "next_cursor": "12"
  }
}
```

When `data.next_cursor` is an empty string (`""`), there are no further pages. Server `type` values are `0` (SSH), `1` (Active Agent), and `2` (Passive Agent).

---

### Get Server Details — `GET /api/v1/automation/server/:id`

- **Scope**: `server:read`
- **Description**: Returns full metadata, billing/network properties, connection metadata, and agent status for server `:id`.

**Path Parameters**

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `int64` (positive) | Yes | Server ID. |

**Example Request**

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server/42"
```

**Example Response (`200 OK`)**

```json
{
  "code": "ok",
  "msg": "Success",
  "data": {
    "id": 42,
    "category": 1,
    "type": 2,
    "name": "Production EU",
    "allow_monitor": true,
    "allow_terminal": false,
    "public_visible": false,
    "weight": 10,
    "note": "Primary node",
    "provider": "ExampleCloud",
    "cycle": 1,
    "start_time": "2026-01-01T00:00:00Z",
    "end_time": "2027-01-01T00:00:00Z",
    "amount": "12 USD",
    "auto_renew": true,
    "bandwidth": "1 Gbps",
    "traffic": "2 TB",
    "traffic_type": 0,
    "note_public": "",
    "address": "",
    "port": 0,
    "username": "",
    "password": "",
    "key_id": 0,
    "agent_status": 1,
    "agent_version": "0.1.20",
    "agent_last_seen_at": "2026-12-05T06:00:00Z",
    "agent_uuid": null
  }
}
```

---

### Create Server — `POST /api/v1/automation/server`

- **Scope**: `server:create`
- **Content-Type**: `application/x-www-form-urlencoded`
- **Constraints**:
  - The URL query string **must be empty**; send all fields in the request body.
  - Maximum request body size is **64 KiB**.
  - Unlike the Web UI, `public_visible` defaults to **`false`** on the Automation API unless you explicitly set `public_visible=true`.
  - Newly created servers automatically inherit the team's default alert rules.

**Common Form Fields**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | Yes | Server display name. |
| `category_id` | `int64` | Yes | Category ID belonging to the API key's team. |
| `mode` | `0` \| `1` \| `2` | Yes | `0` = SSH, `1` = Active Agent, `2` = Passive Agent. |
| `allow_monitor` | `true` \| `false` | No | Enable monitoring (default `false`). |
| `allow_terminal` | `true` \| `false` | No | Enable web terminal (default `false`). |
| `public_visible` | `true` \| `false` | No | Show on public status page (default `false` in automation). |
| `weight` | `int` | No | Display sort weight. |
| `note` | `string` | No | Private note. |
| `note_public` | `string` | No | Public note shown on the status page. |
| `provider` | `string` | No | Billing provider name. |
| `cycle` | `int` | No | Billing cycle code. |
| `start_time` | `string` (RFC 3339) | No | Billing start timestamp. |
| `end_time` | `string` (RFC 3339) | No | Billing expiry timestamp. |
| `amount` | `string` | No | Billing amount text. |
| `auto_renew` | `true` \| `false` | No | Whether the server auto-renews (default `false`). |
| `bandwidth` | `string` | No | Network bandwidth metadata. |
| `traffic` | `string` | No | Network traffic quota metadata. |
| `traffic_type` | `int` | No | Traffic accounting type. |

**Mode-Specific Fields**

| Mode | Fields |
| --- | --- |
| `0` (SSH) | Required: `address`, `port`, `username`, plus `password` and/or `key_id`. Optional: `host_key` (required on retry after HTTP `409` host key confirmation). |
| `1` (Active Agent) | Optional/Recommended: `address`, `port` (where the Hub dials the active agent). |
| `2` (Passive Agent) | None required; the Hub generates an enrollment token. |

#### Mode `2`: Passive Agent Example

```bash
curl --fail-with-body -X POST \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "name=Edge JP" \
  --data-urlencode "category_id=1" \
  --data-urlencode "mode=2" \
  --data-urlencode "allow_monitor=true" \
  "${MOSONA_URL}/api/v1/automation/server"
```

```json
{
  "code": "ok",
  "msg": "Server added",
  "data": {
    "id": 43,
    "hub": "https://mosona.example.com/",
    "enroll_token": "32-character-one-time-token"
  }
}
```

#### Mode `1`: Active Agent Example

```bash
curl --fail-with-body -X POST \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "name=Worker EU" \
  --data-urlencode "category_id=1" \
  --data-urlencode "mode=1" \
  --data-urlencode "address=10.0.1.20" \
  --data-urlencode "port=9000" \
  --data-urlencode "allow_monitor=true" \
  "${MOSONA_URL}/api/v1/automation/server"
```

```json
{
  "code": "ok",
  "msg": "Server added",
  "data": {
    "id": 44,
    "host": "10.0.1.20",
    "port": 9000,
    "agent_uid": "550e8400-e29b-41d4-a716-446655440000",
    "public_key": "<base64-encoded-ed25519-public-key>"
  }
}
```

#### Mode `0`: SSH & Host Key Verification Flow

When creating an SSH server without `host_key`, the Hub probes the SSH host and responds with HTTP `409 Conflict` so you can verify its fingerprint out-of-band before pinning it:

```json
{
  "code": "ssh_host_key_confirmation_required",
  "msg": "SSH host key confirmation required",
  "data": {
    "fingerprint": "SHA256:...",
    "host_key": "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA..."
  }
}
```

Verify `data.fingerprint` against the target machine, then resubmit the same request with `host_key` included:

```bash
curl --fail-with-body -X POST \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "name=DB Primary" \
  --data-urlencode "category_id=1" \
  --data-urlencode "mode=0" \
  --data-urlencode "address=10.0.1.10" \
  --data-urlencode "port=22" \
  --data-urlencode "username=root" \
  --data-urlencode "key_id=3" \
  --data-urlencode "host_key=ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA..." \
  --data-urlencode "allow_monitor=true" \
  "${MOSONA_URL}/api/v1/automation/server"
```

Success returns:

```json
{
  "code": "ok",
  "msg": "Server added",
  "data": {
    "id": 45
  }
}
```

---

### Update Server Metadata — `PATCH /api/v1/automation/server/:id`

- **Scope**: `server:update`
- **Content-Type**: `application/json`
- **Description**: Partially updates server metadata. Omitted fields retain their current values. Unknown JSON fields are rejected, and at least one field must be supplied. Changing `allow_monitor` automatically reconciles the server's monitoring connection. Connection settings and credentials must be managed in the Web UI.

**Allowed JSON Fields**

| Field | Type | Constraints |
| --- | --- | --- |
| `name` | `string` | Non-empty after trimming whitespace. |
| `category` | `int64` | Positive category ID belonging to the same team. |
| `weight` | `int` | Display sort weight. |
| `note` | `string` | Private note. |
| `allow_monitor` | `boolean` | Enable or disable monitoring. |

**Example Request**

```bash
curl --fail-with-body -X PATCH \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  -H "Content-Type: application/json" \
  --data '{"name":"Production EU","allow_monitor":true,"weight":10}' \
  "${MOSONA_URL}/api/v1/automation/server/42"
```

**Example Response (`200 OK`)**

```json
{
  "code": "ok",
  "msg": "Server updated"
}
```

---

### Delete Server — `DELETE /api/v1/automation/server/:id`

- **Scope**: `server:delete`
- **Description**: Stops active monitoring/agent connections, deletes the server record from PostgreSQL, and removes its status history from InfluxDB.

**Example Request**

```bash
curl --fail-with-body -X DELETE \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server/42"
```

**Example Response (`200 OK`)**

```json
{
  "code": "ok",
  "msg": "Server deleted successfully"
}
```

-----

## Monitoring

All monitoring endpoints require the `monitor:read` scope.

### List Monitored Servers & Latest Status — `GET /api/v1/automation/server/monitor`

- **Scope**: `monitor:read`
- **Description**: Returns all servers in the team with monitoring enabled, a map of their latest status snapshots (keyed by server ID), and the Hub's current Unix timestamp (`now`).

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server/monitor"
```

```json
{
  "code": "ok",
  "msg": "Success",
  "data": {
    "servers": [
      {
        "id": 42,
        "name": "Production EU",
        "type": 2,
        "weight": 10,
        "category": 1,
        "allow_terminal": false,
        "os": "Ubuntu 24.04",
        "county": "DE",
        "area": "Germany",
        "core_c": 4,
        "core_t": 8
      }
    ],
    "status": {
      "42": {
        "cpu": 18.5,
        "mem_total_mb": 8192,
        "mem_used_mb": 3120,
        "swap_total_mb": 2048,
        "swap_used_mb": 0,
        "disks": [
          { "mp": "/", "total_gb": 100.0, "used_gb": 34.2 }
        ],
        "disk_read_kib_s": 12.4,
        "disk_write_kib_s": 48.0,
        "disk_read_iops": 3,
        "disk_write_iops": 11,
        "rx_kib_s": 125.6,
        "tx_kib_s": 94.2,
        "rx_total_mb": 14502.5,
        "tx_total_mb": 11890.1,
        "tcp_total": 42,
        "udp_total": 6,
        "time": "2026-12-05T06:00:00Z"
      }
    },
    "now": 1796450400
  }
}
```

---

### Get Monitored Server Info — `GET /api/v1/automation/server/monitor/:id`

- **Scope**: `monitor:read`
- **Description**: Returns detailed hardware/host information (`info`), Hub timestamp (`now`), and a `stale` boolean (`true` if the latest status sample is missing or older than 5 seconds).

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server/monitor/42"
```

```json
{
  "code": "ok",
  "msg": "Success",
  "data": {
    "info": {
      "id": 42,
      "name": "Production EU",
      "type": 2,
      "weight": 10,
      "category": 1,
      "allow_terminal": false,
      "os": "Ubuntu 24.04",
      "hostname": "prod-eu-01",
      "cpu_name": "AMD EPYC 7763",
      "core_c": 4,
      "core_t": 8,
      "kernel": "6.8.0-49-generic",
      "ip": "203.0.113.10",
      "arch": "amd64"
    },
    "now": "2026-12-05T06:00:02Z",
    "stale": false
  }
}
```

---

### Get Historical Chart Metrics — `GET /api/v1/automation/server/monitor/:id/chart`

- **Scope**: `monitor:read`
- **Description**: Returns time-series monitoring data for server `:id`. Responses are cached on the Hub for 30 seconds per `(server_id, time_frame)`.

**Query Parameters**

| Parameter | Required | Allowed Values & Resolution |
| --- | --- | --- |
| `time_frame` | Yes | `1h` (raw), `12h` (15s average), `24h` (minute), `7d` (minute), `30d` (hour), `180d` (day), `365d` (day) |

**Example Request**

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server/monitor/42/chart?time_frame=24h"
```

**Example Response (`200 OK`)**

```json
{
  "code": "ok",
  "msg": "Success",
  "data": [
    {
      "cpu": 18.5,
      "mem_total_mb": 8192,
      "mem_used_mb": 3120,
      "swap_total_mb": 2048,
      "swap_used_mb": 0,
      "disks": [
        { "mp": "/", "total_gb": 100.0, "used_gb": 34.2 }
      ],
      "disk_read_kib_s": 12.4,
      "disk_write_kib_s": 48.0,
      "disk_read_iops": 3,
      "disk_write_iops": 11,
      "rx_kib_s": 125.6,
      "tx_kib_s": 94.2,
      "rx_total_mb": 14502.5,
      "tx_total_mb": 11890.1,
      "time": "2026-12-05T05:59:00Z"
    }
  ]
}
```

---

### Get Real-Time Status — `GET /api/v1/automation/server/monitor/:id/realtime`

- **Scope**: `monitor:read`
- **Description**: Returns the single most recent status record for server `:id`, including TCP/UDP connection counts (`tcp_total`, `udp_total`).

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server/monitor/42/realtime"
```

```json
{
  "code": "ok",
  "msg": "Success",
  "data": {
    "cpu": 18.5,
    "mem_total_mb": 8192,
    "mem_used_mb": 3120,
    "swap_total_mb": 2048,
    "swap_used_mb": 0,
    "disks": [
      { "mp": "/", "total_gb": 100.0, "used_gb": 34.2 }
    ],
    "disk_read_kib_s": 12.4,
    "disk_write_kib_s": 48.0,
    "disk_read_iops": 3,
    "disk_write_iops": 11,
    "rx_kib_s": 125.6,
    "tx_kib_s": 94.2,
    "rx_total_mb": 14502.5,
    "tx_total_mb": 11890.1,
    "tcp_total": 42,
    "udp_total": 6,
    "time": "2026-12-05T06:00:00Z"
  }
}
```

-----

## Categories

### List Categories — `GET /api/v1/automation/category`

- **Scope**: `category:read`
- **Description**: Lists all server categories belonging to the API key's team. Useful for finding valid `category_id` values before creating or updating servers.

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/category"
```

```json
{
  "code": "ok",
  "msg": "Success",
  "data": [
    { "id": 1, "name": "Default", "sort": 0 },
    { "id": 2, "name": "Production", "sort": 1 }
  ]
}
```

-----

## Alerts

### List Alerts & Item Configs — `GET /api/v1/automation/alert`

- **Scope**: `alert:read`
- **Description**: Returns per-server alert rules (`alerts`), team-default alert rules (`team_alerts`), and supported alert item metadata (`item_configs`) including valid min/max/default ranges.

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/alert"
```

```json
{
  "code": "ok",
  "msg": "Success",
  "data": {
    "alerts": {
      "42": [
        {
          "id": 42,
          "item": "cpu_usage",
          "threshold": 85,
          "for_duration": 10
        }
      ]
    },
    "team_alerts": [
      {
        "id": -1,
        "item": "status",
        "threshold": 0,
        "for_duration": 10
      }
    ],
    "item_configs": [
      {
        "item": "cpu_usage",
        "label": "CPU Usage",
        "description": "Trigger when average CPU usage across the window exceeds the threshold.",
        "threshold": { "enabled": true, "min": 1, "max": 100, "default": 80, "unit": "percent" },
        "for_duration": { "enabled": true, "min": 1, "max": 1440, "default": 10, "unit": "minute" },
        "notify_once": false
      }
    ]
  }
}
```

---

### Create or Update Alert Rule — `PUT /api/v1/automation/alert/:id`

- **Scope**: `alert:write`
- **Content-Type**: `application/x-www-form-urlencoded`
- **Path Parameter `:id`**: Positive server ID to target a single server, or `-1` to target team defaults.

**Form Fields**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `item` | `string` | Yes | Alert item name (see [Valid Alert Items & Ranges](#valid-alert-items--ranges)). |
| `threshold` | `int` | Conditional | Required when `threshold` is enabled for `item`. |
| `for_duration` | `int` | Conditional | Lookback duration in minutes; required when `for_duration` is enabled for `item`. |
| `override` | `true` \| `false` | No | Only applies when `:id = -1`. When `true`, also updates existing server rules across the team. |

**Examples**

```bash
# Upsert an alert rule for server #42
curl --fail-with-body -X PUT \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "item=cpu_usage" \
  --data-urlencode "threshold=85" \
  --data-urlencode "for_duration=10" \
  "${MOSONA_URL}/api/v1/automation/alert/42"

# Upsert a team default and apply it to all existing servers
curl --fail-with-body -X PUT \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "item=memory_usage" \
  --data-urlencode "threshold=90" \
  --data-urlencode "for_duration=5" \
  --data-urlencode "override=true" \
  "${MOSONA_URL}/api/v1/automation/alert/-1"
```

**Example Response (`200 OK`)**

```json
{
  "code": "ok",
  "msg": "Alert updated successfully",
  "data": 1
}
```

`data` contains the number of affected rules.

---

### Delete Alert Rule — `DELETE /api/v1/automation/alert/:item/:id`

- **Scope**: `alert:write`
- **Path Parameters**:
  - `:item` — alert item name (e.g. `cpu_usage`)
  - `:id` — positive server ID, or `-1` for team defaults
- **Query Parameter**:
  - `override=true` (optional; only for `:id = -1`, also deletes matching rules on all existing servers)

**Examples**

```bash
# Delete cpu_usage alert on server #42
curl --fail-with-body -X DELETE \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/alert/cpu_usage/42"

# Delete team default and remove matching rules from all servers
curl --fail-with-body -X DELETE \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/alert/memory_usage/-1?override=true"
```

**Example Response (`200 OK`)**

```json
{
  "code": "ok",
  "msg": "Alert deleted successfully",
  "data": 1
}
```

---

### Valid Alert Items & Ranges

| Item | Threshold | For Duration (minutes) | Notes |
| --- | --- | --- | --- |
| `status` | Disabled | `1..1440` (default `10`) | Triggers when no status samples arrive within the window. |
| `cpu_usage` | `1..100` % (default `80`) | `1..1440` (default `10`) | Average CPU usage exceeds threshold. |
| `memory_usage` | `1..100` % (default `80`) | `1..1440` (default `10`) | Average memory usage exceeds threshold. |
| `disk_usage` | `1..100` % (default `80`) | `1..1440` (default `10`) | Any partition's average usage exceeds threshold. |
| `read_iops` | `1..1000000` IOPS (default `1000`) | `1..1440` (default `10`) | Average read IOPS exceeds threshold. |
| `write_iops` | `1..1000000` IOPS (default `1000`) | `1..1440` (default `10`) | Average write IOPS exceeds threshold. |
| `bandwidth` | `1..1000000` Mbps (default `100`) | `1..1440` (default `10`) | Average bandwidth usage exceeds threshold. |
| `expiry_reminder` | `1..7` days (default `3`) | Disabled | Notifies once before a non-auto-renew server expires. |
| `ssh_login` | Disabled | Disabled | Event-driven notification on SSH logins (all server modes). |

-----

## Error Responses

All JSON errors follow `{ "code": "...", "msg": "..." }`:

| HTTP Status | Typical `code` | Meaning |
| --- | --- | --- |
| `400` | `invalid`, `error`, `invalid_category` | Malformed request body, unknown JSON field, invalid ID, invalid category, invalid `time_frame`, or out-of-range alert configuration. |
| `401` | `invalid_api_key` | Missing, malformed, expired, or revoked Bearer API key. |
| `403` | `forbidden`, `ip_not_allowed` | Key lacks the required scope, the key owner's current team role no longer permits the action, or the caller's source IP is not in the key's allowlist. |
| `404` | `not_found`, `server_not_found` | Target server does not exist in the API key's team. |
| `409` | `ssh_host_key_confirmation_required` | SSH server creation requires verifying `data.fingerprint` and resubmitting with `host_key`. |
| `500` | `error` | Internal server or database error. |
| `503` | `init_required` | Hub has not completed initial setup yet. |
