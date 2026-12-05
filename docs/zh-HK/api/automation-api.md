# Automation API

Mosona Manager 於 `/api/v1/automation` 路徑下提供建基於權限作用域與 Bearer Token 認證的 **Automation API（自動化 API）**，適用於指令碼、CI/CD 流水線、監察整合與 AI Agent 呼叫。

> 如需開箱即用的 CLI 工具或讓 AI Agent 直接操作 Mosona Manager，請參閱 [AI Agent Skill](/docs/api/agent-skill)（`mosona-manager-skill`）。

-----

## 個人 API Key

在 Web 介面側邊欄前往 **Security → API Keys** 建立與管理個人 API Key：

1. 選擇該密鑰繫結的**團隊（Team）**。
2. 填寫易於辨識的名稱（1–100 個字元），並只勾選實際需要的權限作用域。
3. 設定到期原則（預設 **90 天**，亦可自訂未來時間或設為永不到期）。
4. 可選設定 **IP 白名單**（1–32 個 IPv4／IPv6 位址或 CIDR 網段）。
5. 立即複製產生的完整密鑰（`msk_...`）——完整密鑰**只會在建立時顯示一次**，Hub 端只會儲存其 SHA-256 雜湊摘要。

### 角色繼承、撤銷與稽核

- **繫結團隊並動態繼承角色**：每個 API Key 會即時沿用你在所繫結團隊中的**現時角色**。只有團隊管理員（`role = 0`）可以授予或使用寫入權限；若你的角色被降級，寫入權限會立即失效；若你退出或被移出團隊，對應密鑰會級聯失效。
- **撤銷與輪換**：撤銷密鑰後，所有後續請求會立即被拒。如需無中斷輪換密鑰，請先建立新密鑰、更新用戶端設定，再撤銷舊密鑰。
- **保安稽核日誌**：API Key 的建立、更新、撤銷，以及每次成功的（`2xx`）寫入請求，均會記錄在所屬團隊的保安日誌中。

-----

## 認證方式

透過 **HTTPS** 向主 Hub 域名（請勿使用公開狀態頁域名）發送請求，並在標頭中帶上 `Authorization: Bearer`：

```bash
export MOSONA_URL="https://mosona.example.com"
export MOSONA_API_KEY="msk_your_api_key_here"

curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server"
```

所有 `/api/v1/automation` 回應均會附帶 `Cache-Control: no-store`。缺少、格式錯誤、已到期或已撤銷的密鑰會傳回 HTTP `401`（附帶 `WWW-Authenticate: Bearer` 及 `code: "invalid_api_key"`）。

-----

## 權限作用域（Scopes）

讀寫權限於每個 API Key 上逐項獨立授予。下表所有路由均以 `/api/v1/automation` 為前綴。

| Scope | 類型 | 允許存取的路由 |
| --- | --- | --- |
| `server:read` | 唯讀 | `GET /server`、`GET /server/:id` |
| `monitor:read` | 唯讀 | `GET /server/monitor`、`GET /server/monitor/:id`、`GET /server/monitor/:id/chart`、`GET /server/monitor/:id/realtime` |
| `category:read` | 唯讀 | `GET /category` |
| `alert:read` | 唯讀 | `GET /alert` |
| `alert:write` | 寫入 | `PUT /alert/:id`、`DELETE /alert/:item/:id` |
| `server:create` | 寫入 | `POST /server` |
| `server:update` | 寫入 | `PATCH /server/:id` |
| `server:delete` | 寫入 | `DELETE /server/:id` |

> **刻意排除的路由**：只限瀏覽器工作階段使用的功能——包括 Web 終端機 WebSocket、監察 SSE 串流、API Key 管理、分類寫入、SSH 密鑰管理及修改伺服器連線憑證——不會暴露在 `/api/v1/automation` 中，須於 Web UI 管理。

-----

## IP 白名單與反向代理

當 API Key 設定了 IP 白名單（最多 32 個 IPv4／IPv6 位址或 CIDR 網段）時，來自白名單以外的請求會傳回 HTTP `403`（`code: "ip_not_allowed"`）。

- **Hub 直接對外暴露**：Hub 直接驗證 TCP 連線的對端位址。
- **位於反向代理之後**：於 Hub 環境變數透過 `API_KEY_TRUSTED_PROXY_CIDRS` 設定受信任**代理伺服器**的位址或 CIDR（以逗號或空白分隔）：

```bash
API_KEY_TRUSTED_PROXY_CIDRS=10.20.0.5/32,172.16.0.0/12
```

請設定反向代理將直連用戶端 IP 附加至 `X-Forwarded-For`（或覆寫為經核實的用戶端 IP）。當請求來自受信任代理時，Hub 會**由右至左**解析 `X-Forwarded-For`，取第一個不屬於 `API_KEY_TRUSTED_PROXY_CIDRS` 的位址進行白名單驗證；若受信任代理未提供可用的用戶端位址，驗證會以安全失敗（fail-closed）原則傳回 HTTP `403`。

-----

## 連線測試

### `GET /api/ping`

檢查 Hub 是否可達，**無需**認證。

```bash
curl "${MOSONA_URL}/api/ping"
```

回應（`200 OK`，`text/plain`）：

```bash
pong!
```

-----

## 伺服器（Servers）

### 列出伺服器 — `GET /api/v1/automation/server`

- **所需作用域**：`server:read`
- **說明**：按 `id DESC` 倒序列出所屬團隊中的伺服器（包括未啟用監察的伺服器），每頁最多傳回 **50** 筆。

**Query 參數**

| 參數 | 類型 | 必填 | 說明 |
| --- | --- | --- | --- |
| `cursor` | `int64`（正整數） | 否 | 上一頁回應中的 `data.next_cursor`，取得首頁時省略。 |

**請求範例**

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server?cursor=42"
```

**回應範例（`200 OK`）**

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

當 `data.next_cursor` 為空字串（`""`）時表示已到達最後一頁。`type` 值分別代表 `0`（SSH）、`1`（主動 Agent）及 `2`（被動 Agent）。

---

### 取得伺服器詳情 — `GET /api/v1/automation/server/:id`

- **所需作用域**：`server:read`
- **說明**：傳回指定伺服器 `:id` 的完整中繼資料、計費／網絡資訊、連線設定中繼資料及 Agent 狀態。

**路徑參數**

| 參數 | 類型 | 必填 | 說明 |
| --- | --- | --- | --- |
| `id` | `int64`（正整數） | 是 | 伺服器 ID。 |

**請求範例**

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server/42"
```

**回應範例（`200 OK`）**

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

### 建立伺服器 — `POST /api/v1/automation/server`

- **所需作用域**：`server:create`
- **Content-Type**：`application/x-www-form-urlencoded`
- **限制條件**：
  - URL 查詢字串**必須為空**，所有欄位均須透過請求本文表單傳送。
  - 請求本文大小上限為 **64 KiB**。
  - 與 Web UI 不同，Automation API 的 `public_visible` 預設為 **`false`**（只有明確傳入 `public_visible=true` 才會於公開狀態頁顯示）。
  - 新建立的伺服器會自動繼承所屬團隊的預設告警規則。

**通用表單欄位**

| 欄位 | 類型 | 必填 | 說明 |
| --- | --- | --- | --- |
| `name` | `string` | 是 | 伺服器顯示名稱。 |
| `category_id` | `int64` | 是 | 屬於所屬團隊的分類 ID。 |
| `mode` | `0` \| `1` \| `2` | 是 | `0` = SSH，`1` = 主動 Agent，`2` = 被動 Agent。 |
| `allow_monitor` | `true` \| `false` | 否 | 是否啟用監察（預設 `false`）。 |
| `allow_terminal` | `true` \| `false` | 否 | 是否啟用 Web 終端機（預設 `false`）。 |
| `public_visible` | `true` \| `false` | 否 | 是否於公開狀態頁顯示（Automation API 預設 `false`）。 |
| `weight` | `int` | 否 | 顯示排序權重。 |
| `note` | `string` | 否 | 內部備註。 |
| `note_public` | `string` | 否 | 公開狀態頁備註。 |
| `provider` | `string` | 否 | 服務供應商名稱。 |
| `cycle` | `int` | 否 | 計費週期代碼。 |
| `start_time` | `string`（RFC 3339） | 否 | 計費開始時間。 |
| `end_time` | `string`（RFC 3339） | 否 | 到期時間。 |
| `amount` | `string` | 否 | 費用金額描述。 |
| `auto_renew` | `true` \| `false` | 否 | 是否自動續費（預設 `false`）。 |
| `bandwidth` | `string` | 否 | 頻寬中繼資料。 |
| `traffic` | `string` | 否 | 流量配額中繼資料。 |
| `traffic_type` | `int` | 否 | 流量統計類型。 |

**各模式專用欄位**

| 模式 | 欄位說明 |
| --- | --- |
| `0`（SSH） | 必填：`address`、`port`、`username`，以及 `password` 及／或 `key_id`。可選：`host_key`（首次探測傳回 HTTP `409` 後帶上已核對的公鑰重新提交）。 |
| `1`（主動 Agent） | 可選／建議：`address`、`port`（Hub 主動連線 Agent 的位址與連接埠）。 |
| `2`（被動 Agent） | 無需額外連線欄位，Hub 會自動產生一次性登記權杖 `enroll_token`。 |

#### 模式 `2`：被動 Agent 範例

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

#### 模式 `1`：主動 Agent 範例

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

#### 模式 `0`：SSH 與主機密鑰確認流程

首次建立 SSH 伺服器且未提供 `host_key` 時，Hub 會探測目標主機並傳回 HTTP `409 Conflict`，供你在鎖定主機密鑰前先以帶外方式核對指紋：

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

與目標伺服器核對 `data.fingerprint` 無誤後，附帶 `host_key` 重新提交：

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

成功建立後的回應：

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

### 更新伺服器中繼資料 — `PATCH /api/v1/automation/server/:id`

- **所需作用域**：`server:update`
- **Content-Type**：`application/json`
- **說明**：局部更新伺服器中繼資料，未傳入的欄位會保留原值。未知的 JSON 欄位會被拒絕，且最少須提供一個有效欄位。更改 `allow_monitor` 會自動協調（reconcile）伺服器的監察連線。連線參數與憑證請於 Web UI 管理。

**允許的 JSON 欄位**

| 欄位 | 類型 | 限制 |
| --- | --- | --- |
| `name` | `string` | 去除首尾空白後不可為空。 |
| `category` | `int64` | 須為屬於所屬團隊的正整數分類 ID。 |
| `weight` | `int` | 顯示排序權重。 |
| `note` | `string` | 內部備註。 |
| `allow_monitor` | `boolean` | 啟用或停用監察。 |

**請求範例**

```bash
curl --fail-with-body -X PATCH \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  -H "Content-Type: application/json" \
  --data '{"name":"Production EU","allow_monitor":true,"weight":10}' \
  "${MOSONA_URL}/api/v1/automation/server/42"
```

**回應範例（`200 OK`）**

```json
{
  "code": "ok",
  "msg": "Server updated"
}
```

---

### 刪除伺服器 — `DELETE /api/v1/automation/server/:id`

- **所需作用域**：`server:delete`
- **說明**：停止活躍的監察與 Agent 連線，從 PostgreSQL 刪除該伺服器記錄，並清除其於 InfluxDB 的狀態歷史資料。

**請求範例**

```bash
curl --fail-with-body -X DELETE \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server/42"
```

**回應範例（`200 OK`）**

```json
{
  "code": "ok",
  "msg": "Server deleted successfully"
}
```

-----

## 監察資料（Monitoring）

所有監察介面均須具備 `monitor:read` 作用域。

### 列出受監察伺服器與最新狀態 — `GET /api/v1/automation/server/monitor`

- **所需作用域**：`monitor:read`
- **說明**：傳回團隊內所有已啟用監察的伺服器、按伺服器 ID 索引的最新狀態快照對應表（`status`），以及 Hub 現時的 Unix 時間戳記（`now`）。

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

### 取得單台受監察伺服器詳情 — `GET /api/v1/automation/server/monitor/:id`

- **所需作用域**：`monitor:read`
- **說明**：傳回主機的軟硬件詳細資訊（`info`）、Hub 現時時間（`now`）以及 `stale` 旗標（當最新狀態缺失或超過 5 秒未更新時為 `true`）。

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

### 取得歷史圖表指標 — `GET /api/v1/automation/server/monitor/:id/chart`

- **所需作用域**：`monitor:read`
- **說明**：傳回指定伺服器的時間序列監察資料。Hub 會按 `(server_id, time_frame)` 快取回應 30 秒。

**Query 參數**

| 參數 | 必填 | 允許值與聚合粒度 |
| --- | --- | --- |
| `time_frame` | 是 | `1h`（原始取樣）、`12h`（15 秒平均）、`24h`（分鐘）、`7d`（分鐘）、`30d`（小時）、`180d`（日）、`365d`（日） |

**請求範例**

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/server/monitor/42/chart?time_frame=24h"
```

**回應範例（`200 OK`）**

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

### 取得即時狀態 — `GET /api/v1/automation/server/monitor/:id/realtime`

- **所需作用域**：`monitor:read`
- **說明**：傳回伺服器 `:id` 最新一筆狀態記錄，包含 TCP／UDP 連線數（`tcp_total`、`udp_total`）。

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

## 分類（Categories）

### 列出分類 — `GET /api/v1/automation/category`

- **所需作用域**：`category:read`
- **說明**：列出所屬團隊下的全部伺服器分類，常用於建立或更新伺服器前查詢有效的 `category_id`。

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

## 告警規則（Alerts）

### 列出告警規則與設定項 — `GET /api/v1/automation/alert`

- **所需作用域**：`alert:read`
- **說明**：傳回個別伺服器的告警規則（`alerts`）、團隊預設告警規則（`team_alerts`），以及全部支援告警項目的元資訊與合法取值範圍（`item_configs`）。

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

### 建立或更新告警規則 — `PUT /api/v1/automation/alert/:id`

- **所需作用域**：`alert:write`
- **Content-Type**：`application/x-www-form-urlencoded`
- **路徑參數 `:id`**：正整數表示指定伺服器 ID；`-1` 表示團隊預設規則。

**表單欄位**

| 欄位 | 類型 | 必填 | 說明 |
| --- | --- | --- | --- |
| `item` | `string` | 是 | 告警項目名稱（參見 [有效告警項目與取值範圍](#有效告警項目與取值範圍)）。 |
| `threshold` | `int` | 條件必填 | 當該告警項目啟用了 `threshold` 時必填。 |
| `for_duration` | `int` | 條件必填 | 持續時間視窗（分鐘），當該告警項目啟用了 `for_duration` 時必填。 |
| `override` | `true` \| `false` | 否 | 只限 `:id = -1` 時生效；設為 `true` 會同時覆寫更新團隊內現有伺服器的對應規則。 |

**請求範例**

```bash
# 為伺服器 #42 設定 cpu_usage 告警
curl --fail-with-body -X PUT \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "item=cpu_usage" \
  --data-urlencode "threshold=85" \
  --data-urlencode "for_duration=10" \
  "${MOSONA_URL}/api/v1/automation/alert/42"

# 設定團隊預設規則並同步覆寫現有伺服器
curl --fail-with-body -X PUT \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "item=memory_usage" \
  --data-urlencode "threshold=90" \
  --data-urlencode "for_duration=5" \
  --data-urlencode "override=true" \
  "${MOSONA_URL}/api/v1/automation/alert/-1"
```

**回應範例（`200 OK`）**

```json
{
  "code": "ok",
  "msg": "Alert updated successfully",
  "data": 1
}
```

`data` 為受影響的規則數量。

---

### 刪除告警規則 — `DELETE /api/v1/automation/alert/:item/:id`

- **所需作用域**：`alert:write`
- **路徑參數**：
  - `:item` — 告警項目名稱（例如 `cpu_usage`）
  - `:id` — 正整數伺服器 ID，或 `-1` 表示團隊預設規則
- **Query 參數**：
  - `override=true`（可選，只限 `:id = -1`；同時刪除團隊內現有伺服器的對應規則）

**請求範例**

```bash
# 刪除伺服器 #42 的 cpu_usage 告警
curl --fail-with-body -X DELETE \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/alert/cpu_usage/42"

# 刪除團隊預設規則並移除所有伺服器的對應規則
curl --fail-with-body -X DELETE \
  -H "Authorization: Bearer ${MOSONA_API_KEY}" \
  "${MOSONA_URL}/api/v1/automation/alert/memory_usage/-1?override=true"
```

**回應範例（`200 OK`）**

```json
{
  "code": "ok",
  "msg": "Alert deleted successfully",
  "data": 1
}
```

---

### 有效告警項目與取值範圍

| 告警項目（`item`） | 閾值（`threshold`） | 持續時間（`for_duration`，分鐘） | 說明 |
| --- | --- | --- | --- |
| `status` | 停用 | `1..1440`（預設 `10`） | 視窗期內無狀態上報時觸發離線告警。 |
| `cpu_usage` | `1..100` %（預設 `80`） | `1..1440`（預設 `10`） | 視窗期平均 CPU 使用率超出閾值。 |
| `memory_usage` | `1..100` %（預設 `80`） | `1..1440`（預設 `10`） | 視窗期平均記憶體使用率超出閾值。 |
| `disk_usage` | `1..100` %（預設 `80`） | `1..1440`（預設 `10`） | 任一分割區視窗期平均使用率超出閾值。 |
| `read_iops` | `1..1000000` IOPS（預設 `1000`） | `1..1440`（預設 `10`） | 視窗期平均讀取 IOPS 超出閾值。 |
| `write_iops` | `1..1000000` IOPS（預設 `1000`） | `1..1440`（預設 `10`） | 視窗期平均寫入 IOPS 超出閾值。 |
| `bandwidth` | `1..1000000` Mbps（預設 `100`） | `1..1440`（預設 `10`） | 視窗期平均頻寬超出閾值。 |
| `expiry_reminder` | `1..7` 天（預設 `3`） | 停用 | 非自動續費伺服器臨近到期時通知一次。 |
| `ssh_login` | 停用 | 停用 | Linux 伺服器發生 SSH 登入時即時推送通知（支援全部模式）。 |

-----

## 錯誤碼說明

所有 JSON 錯誤回應均採用 `{ "code": "...", "msg": "..." }` 格式：

| HTTP 狀態碼 | 常見 `code` | 含義 |
| --- | --- | --- |
| `400` | `invalid`、`error`、`invalid_category` | 請求本文格式錯誤、包含未知 JSON 欄位、ID／分類／`time_frame` 無效，或告警設定超出範圍。 |
| `401` | `invalid_api_key` | 缺少 API Key，或密鑰無效、已到期、已撤銷。 |
| `403` | `forbidden`、`ip_not_allowed` | 密鑰缺少所需作用域、建立者的現時團隊角色不再具備寫入權限，或來源 IP 不在白名單內。 |
| `404` | `not_found`、`server_not_found` | 目標伺服器不存在於所屬團隊內。 |
| `409` | `ssh_host_key_confirmation_required` | 建立 SSH 伺服器前須人工核對 `data.fingerprint` 並附帶 `host_key` 重新提交。 |
| `500` | `error` | 伺服器內部或資料庫錯誤。 |
| `503` | `init_required` | Hub 尚未完成初始化設定。 |
