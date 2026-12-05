# Automation API

Mosona Manager 在 `/api/v1/automation` 路径下提供基于作用域与 Bearer Token 认证的 **Automation API（自动化 API）**，适用于脚本、CI/CD 流水线、监控集成与 AI Agent 调用。

> 如果需要开箱即用的 CLI 工具或让 AI Agent 直接操作 Mosona Manager，请参阅 [AI Agent Skill](/docs/api/agent-skill)（`mosona-manager-skill`）。

-----

## 个人 API Key

在 Web 界面左侧栏进入 **Security → API Keys** 创建与管理个人 API Key：

1. 选择该密钥绑定的**团队（Team）**。
2. 填写便于识别的名称（1–100 个字符），并仅勾选实际需要的权限作用域。
3. 设置过期策略（默认 **90 天**，也可自定义未来时间或设为永不过期）。
4. 可选配置 **IP 白名单**（1–32 个 IPv4/IPv6 地址或 CIDR 网段）。
5. 立即复制生成的完整密钥（`msk_...`）——完整密钥**仅在创建时显示一次**，Hub 端仅保存其 SHA-256 哈希摘要。

### 角色继承、吊销与审计

- **绑定团队并动态继承角色**：每个 API Key 会实时沿用你在所绑定团队中的**当前角色**。只有团队管理员（`role = 0`）才能授予或使用写权限；若你的角色被降级，写权限会立即失效；若你退出或被移出该团队，对应密钥会级联失效。
- **吊销与轮换**：吊销密钥后，所有后续请求将立即被拒绝。如需无中断轮换密钥，请先创建新密钥、更新脚本配置，再吊销旧密钥。
- **安全审计日志**：API Key 的创建、更新、吊销，以及每次成功的（`2xx`）写操作都会记录到对应团队的安全日志中。

-----

## 认证方式

通过 **HTTPS** 向主 Hub 域名（不要使用公开状态页域名）发送请求，并在请求头中携带 `Authorization: Bearer`：

```bash
export MOSONA_URL="https://mosona.example.com"
export MOSONA_API_KEY="msk_your_api_key_here"

curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server"
```

所有 `/api/v1/automation` 响应均附带 `Cache-Control: no-store`。缺失、格式错误、已过期或已吊销的密钥将返回 HTTP `401`（携带 `WWW-Authenticate: Bearer` 与 `code: "invalid_api_key"`）。

-----

## 权限作用域（Scopes）

读写权限在每个 API Key 上按项独立授予。下表所有路由均以 `/api/v1/automation` 为前缀。

| Scope | 类型 | 允许访问的路由 |
| --- | --- | --- |
| `server:read` | 只读 | `GET /server`、`GET /server/:id` |
| `monitor:read` | 只读 | `GET /server/monitor`、`GET /server/monitor/:id`、`GET /server/monitor/:id/chart`、`GET /server/monitor/:id/realtime` |
| `category:read` | 只读 | `GET /category` |
| `alert:read` | 只读 | `GET /alert` |
| `alert:write` | 写入 | `PUT /alert/:id`、`DELETE /alert/:item/:id` |
| `server:create` | 写入 | `POST /server` |
| `server:update` | 写入 | `PATCH /server/:id` |
| `server:delete` | 写入 | `DELETE /server/:id` |

> **刻意排除的路由**：仅限浏览器会话使用的能力——包括 Web 终端 WebSocket、监控 SSE 流、API Key 管理、分类写入、SSH 密钥管理以及修改服务器连接凭据——不会暴露在 `/api/v1/automation` 中，需在 Web UI 中管理。

-----

## IP 白名单与反向代理

当 API Key 配置了 IP 白名单（最多 32 个 IPv4/IPv6 地址或 CIDR 网段）时，来自白名单之外的请求将返回 HTTP `403`（`code: "ip_not_allowed"`）。

- **Hub 直接对外暴露**：Hub 直接校验 TCP 连接的对端地址。
- **位于反向代理之后**：在 Hub 环境变量中通过 `API_KEY_TRUSTED_PROXY_CIDRS` 配置受信任**代理服务器**的地址或 CIDR（以逗号或空白分隔）：

```bash
API_KEY_TRUSTED_PROXY_CIDRS=10.20.0.5/32,172.16.0.0/12
```

请配置反向代理将直连客户端 IP 追加到 `X-Forwarded-For`（或覆盖为经校验的客户端 IP）。当请求来自受信任代理时，Hub 会**从右向左**解析 `X-Forwarded-For`，取第一个不属于 `API_KEY_TRUSTED_PROXY_CIDRS` 的地址进行白名单校验；若受信任代理未提供可用的客户端地址，校验会按安全失败（fail-closed）策略返回 HTTP `403`。

-----

## 连通性检查

### `GET /api/ping`

检查 Hub 是否可达，**无需**认证。

```bash
curl "${MOSONA_URL}/api/ping"
```

响应（`200 OK`，`text/plain`）：

```bash
pong!
```

-----

## 服务器（Servers）

### 获取服务器列表 — `GET /api/v1/automation/server`

- **所需作用域**：`server:read`
- **说明**：按 `id DESC` 倒序列出当前团队中的服务器（包含未开启监控的服务器），每页最多返回 **50** 条。

**Query 参数**

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `cursor` | `int64`（正整数） | 否 | 上一页响应中的 `data.next_cursor`，获取首页时省略。 |

**请求示例**

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server?cursor=42"
```

**响应示例（`200 OK`）**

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

当 `data.next_cursor` 为空字符串（`""`）时表示已到达最后一页。`type` 取值为 `0`（SSH）、`1`（主动 Agent）、`2`（被动 Agent）。

---

### 获取服务器详情 — `GET /api/v1/automation/server/:id`

- **所需作用域**：`server:read`
- **说明**：返回指定服务器 `:id` 的完整元数据、计费/网络信息、连接配置元数据以及 Agent 状态。

**路径参数**

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | `int64`（正整数） | 是 | 服务器 ID。 |

**请求示例**

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server/42"
```

**响应示例（`200 OK`）**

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

### 创建服务器 — `POST /api/v1/automation/server`

- **所需作用域**：`server:create`
- **Content-Type**：`application/x-www-form-urlencoded`
- **约束条件**：
  - URL 查询字符串**必须为空**，所有参数均通过请求体表单发送。
  - 请求体大小上限为 **64 KiB**。
  - 与 Web UI 不同，Automation API 中 `public_visible` 默认为 **`false`**（仅当显式传入 `public_visible=true` 时才在公开状态页显示）。
  - 新创建的服务器会自动继承当前团队的默认告警规则。

**通用表单字段**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `name` | `string` | 是 | 服务器显示名称。 |
| `category_id` | `int64` | 是 | 属于当前团队的分类 ID。 |
| `mode` | `0` \| `1` \| `2` | 是 | `0` = SSH，`1` = 主动 Agent，`2` = 被动 Agent。 |
| `allow_monitor` | `true` \| `false` | 否 | 是否启用监控（默认 `false`）。 |
| `allow_terminal` | `true` \| `false` | 否 | 是否启用 Web 终端（默认 `false`）。 |
| `public_visible` | `true` \| `false` | 否 | 是否在公开状态页展示（Automation API 默认 `false`）。 |
| `weight` | `int` | 否 | 展示排序权重。 |
| `note` | `string` | 否 | 内部备注。 |
| `note_public` | `string` | 否 | 公开状态页备注。 |
| `provider` | `string` | 否 | 服务商名称。 |
| `cycle` | `int` | 否 | 计费周期枚举值。 |
| `start_time` | `string`（RFC 3339） | 否 | 计费开始时间。 |
| `end_time` | `string`（RFC 3339） | 否 | 到期时间。 |
| `amount` | `string` | 否 | 费用金额描述。 |
| `auto_renew` | `true` \| `false` | 否 | 是否自动续费（默认 `false`）。 |
| `bandwidth` | `string` | 否 | 带宽元数据。 |
| `traffic` | `string` | 否 | 流量配额元数据。 |
| `traffic_type` | `int` | 否 | 流量统计类型。 |

**各模式专用字段**

| 模式 | 字段说明 |
| --- | --- |
| `0`（SSH） | 必填：`address`、`port`、`username`，以及 `password` 和/或 `key_id`。可选：`host_key`（首次探测返回 HTTP `409` 后携带确认过的公钥重新提交）。 |
| `1`（主动 Agent） | 可选/建议：`address`、`port`（Hub 主动连接 Agent 的地址与端口）。 |
| `2`（被动 Agent） | 无需额外连接字段，Hub 会自动生成一次性注册令牌 `enroll_token`。 |

#### 模式 `2`：被动 Agent 示例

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

#### 模式 `1`：主动 Agent 示例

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

#### 模式 `0`：SSH 与主机密钥确认流程

首次创建 SSH 服务器且未传入 `host_key` 时，Hub 会探测目标主机并返回 HTTP `409 Conflict`，供你在固定主机密钥前通过带外方式核对指纹：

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

与目标服务器核对 `data.fingerprint` 无误后，携带 `host_key` 重新提交：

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

创建成功响应：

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

### 更新服务器元数据 — `PATCH /api/v1/automation/server/:id`

- **所需作用域**：`server:update`
- **Content-Type**：`application/json`
- **说明**：部分更新服务器元数据，未传入的字段保留原值。拒绝未知 JSON 字段，且至少需传入一个有效字段。修改 `allow_monitor` 会自动协调（reconcile）该服务器的监控连接。连接参数与凭据请在 Web UI 中修改。

**允许的 JSON 字段**

| 字段 | 类型 | 约束 |
| --- | --- | --- |
| `name` | `string` | 去除首尾空白后不能为空。 |
| `category` | `int64` | 必须为属于当前团队的正整数分类 ID。 |
| `weight` | `int` | 展示排序权重。 |
| `note` | `string` | 内部备注。 |
| `allow_monitor` | `boolean` | 开启或关闭监控。 |

**请求示例**

```bash
curl --fail-with-body -X PATCH \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  -H "Content-Type: application/json" \
  --data '{"name":"Production EU","allow_monitor":true,"weight":10}' \
  "${MOSONA_URL}/api/v1/automation/server/42"
```

**响应示例（`200 OK`）**

```json
{
  "code": "ok",
  "msg": "Server updated"
}
```

---

### 删除服务器 — `DELETE /api/v1/automation/server/:id`

- **所需作用域**：`server:delete`
- **说明**：停止活跃的监控与 Agent 连接，从 PostgreSQL 删除该服务器记录，并清除其在 InfluxDB 中的状态历史数据。

**请求示例**

```bash
curl --fail-with-body -X DELETE \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server/42"
```

**响应示例（`200 OK`）**

```json
{
  "code": "ok",
  "msg": "Server deleted successfully"
}
```

-----

## 监控数据（Monitoring）

所有监控接口均需要 `monitor:read` 作用域。

### 获取受监控服务器与最新状态 — `GET /api/v1/automation/server/monitor`

- **所需作用域**：`monitor:read`
- **说明**：返回团队中所有开启监控的服务器列表、按服务器 ID 索引的最新状态快照映射（`status`），以及 Hub 当前 Unix 时间戳（`now`）。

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

### 获取单个受监控服务器详情 — `GET /api/v1/automation/server/monitor/:id`

- **所需作用域**：`monitor:read`
- **说明**：返回主机的软硬件详细信息（`info`）、Hub 当前时间（`now`）以及 `stale` 标记（当最新状态缺失或超过 5 秒未更新时为 `true`）。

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

### 获取历史图表指标 — `GET /api/v1/automation/server/monitor/:id/chart`

- **所需作用域**：`monitor:read`
- **说明**：返回指定服务器的时间序列监控数据。Hub 会按 `(server_id, time_frame)` 缓存响应 30 秒。

**Query 参数**

| 参数 | 必填 | 可选值与聚合粒度 |
| --- | --- | --- |
| `time_frame` | 是 | `1h`（原始采样）、`12h`（15 秒均值）、`24h`（分钟）、`7d`（分钟）、`30d`（小时）、`180d`（天）、`365d`（天） |

**请求示例**

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server/monitor/42/chart?time_frame=24h"
```

**响应示例（`200 OK`）**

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

### 获取实时状态 — `GET /api/v1/automation/server/monitor/:id/realtime`

- **所需作用域**：`monitor:read`
- **说明**：返回服务器 `:id` 最新的一条状态记录，包含 TCP/UDP 连接数（`tcp_total`、`udp_total`）。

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

## 分类（Categories）

### 获取分类列表 — `GET /api/v1/automation/category`

- **所需作用域**：`category:read`
- **说明**：列出当前团队下的所有服务器分类。常用于在创建或更新服务器前查询有效的 `category_id`。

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

## 告警规则（Alerts）

### 获取告警列表与配置项 — `GET /api/v1/automation/alert`

- **所需作用域**：`alert:read`
- **说明**：返回单台服务器的告警规则（`alerts`）、团队默认告警规则（`team_alerts`），以及所有支持告警项的元信息与合法取值范围（`item_configs`）。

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

### 创建或更新告警规则 — `PUT /api/v1/automation/alert/:id`

- **所需作用域**：`alert:write`
- **Content-Type**：`application/x-www-form-urlencoded`
- **路径参数 `:id`**：正整数表示指定服务器 ID；`-1` 表示团队默认规则。

**表单字段**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `item` | `string` | 是 | 告警项名称（参见 [有效告警项与取值范围](#有效告警项与取值范围)）。 |
| `threshold` | `int` | 条件必填 | 当该告警项启用了 `threshold` 时必填。 |
| `for_duration` | `int` | 条件必填 | 持续时间窗口（分钟），当该告警项启用了 `for_duration` 时必填。 |
| `override` | `true` \| `false` | 否 | 仅当 `:id = -1` 时生效；设为 `true` 会同时覆盖更新团队内已有服务器的对应规则。 |

**请求示例**

```bash
# 为服务器 #42 设置 cpu_usage 告警
curl --fail-with-body -X PUT \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "item=cpu_usage" \
  --data-urlencode "threshold=85" \
  --data-urlencode "for_duration=10" \
  "${MOSONA_URL}/api/v1/automation/alert/42"

# 设置团队默认规则并同步覆盖已有服务器
curl --fail-with-body -X PUT \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "item=memory_usage" \
  --data-urlencode "threshold=90" \
  --data-urlencode "for_duration=5" \
  --data-urlencode "override=true" \
  "${MOSONA_URL}/api/v1/automation/alert/-1"
```

**响应示例（`200 OK`）**

```json
{
  "code": "ok",
  "msg": "Alert updated successfully",
  "data": 1
}
```

`data` 为受影响的规则数量。

---

### 删除告警规则 — `DELETE /api/v1/automation/alert/:item/:id`

- **所需作用域**：`alert:write`
- **路径参数**：
  - `:item` — 告警项名称（如 `cpu_usage`）
  - `:id` — 正整数服务器 ID，或 `-1` 表示团队默认规则
- **Query 参数**：
  - `override=true`（可选，仅 `:id = -1` 时有效；同时删除团队内已有服务器的对应规则）

**请求示例**

```bash
# 删除服务器 #42 的 cpu_usage 告警
curl --fail-with-body -X DELETE \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/alert/cpu_usage/42"

# 删除团队默认规则并移除所有服务器的对应规则
curl --fail-with-body -X DELETE \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/alert/memory_usage/-1?override=true"
```

**响应示例（`200 OK`）**

```json
{
  "code": "ok",
  "msg": "Alert deleted successfully",
  "data": 1
}
```

---

### 有效告警项与取值范围

| 告警项（`item`） | 阈值（`threshold`） | 持续时间（`for_duration`，分钟） | 说明 |
| --- | --- | --- | --- |
| `status` | 禁用 | `1..1440`（默认 `10`） | 窗口期内无状态上报时触发离线告警。 |
| `cpu_usage` | `1..100` %（默认 `80`） | `1..1440`（默认 `10`） | 窗口期平均 CPU 使用率超过阈值。 |
| `memory_usage` | `1..100` %（默认 `80`） | `1..1440`（默认 `10`） | 窗口期平均内存使用率超过阈值。 |
| `disk_usage` | `1..100` %（默认 `80`） | `1..1440`（默认 `10`） | 任一分区窗口期平均使用率超过阈值。 |
| `read_iops` | `1..1000000` IOPS（默认 `1000`） | `1..1440`（默认 `10`） | 窗口期平均读 IOPS 超过阈值。 |
| `write_iops` | `1..1000000` IOPS（默认 `1000`） | `1..1440`（默认 `10`） | 窗口期平均写 IOPS 超过阈值。 |
| `bandwidth` | `1..1000000` Mbps（默认 `100`） | `1..1440`（默认 `10`） | 窗口期平均带宽超过阈值。 |
| `expiry_reminder` | `1..7` 天（默认 `3`） | 禁用 | 非自动续费服务器临近到期时通知一次。 |
| `ssh_login` | 禁用 | 禁用 | Linux 服务器发生 SSH 登录时实时推送通知（支持全部模式）。 |

-----

## 错误码说明

所有 JSON 错误响应均采用 `{ "code": "...", "msg": "..." }` 格式：

| HTTP 状态码 | 常见 `code` | 含义 |
| --- | --- | --- |
| `400` | `invalid`、`error`、`invalid_category` | 请求体格式错误、包含未知 JSON 字段、ID/分类/`time_frame` 非法，或告警参数超出范围。 |
| `401` | `invalid_api_key` | 缺少 API Key，或密钥无效、已过期、已吊销。 |
| `403` | `forbidden`、`ip_not_allowed` | 密钥缺少所需作用域、创建者团队角色不再具备写权限，或来源 IP 不在白名单内。 |
| `404` | `not_found`、`server_not_found` | 目标服务器不存在于当前团队中。 |
| `409` | `ssh_host_key_confirmation_required` | 创建 SSH 服务器前需人工核对 `data.fingerprint` 并携带 `host_key` 重新提交。 |
| `500` | `error` | 服务器内部或数据库错误。 |
| `503` | `init_required` | Hub 尚未完成初始化设置。 |
