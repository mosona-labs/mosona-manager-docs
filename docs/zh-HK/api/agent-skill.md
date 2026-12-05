# AI Agent Skill

[`mosona-manager-skill`](https://github.com/mosona-labs/mosona-manager-skill) 是官方維護的 AI Agent Skill 與零依賴 Python 3 CLI，用於透過 [Automation API](/docs/api/automation-api)（`/api/v1/automation`）操作 Mosona Manager。

它為支援 Skills 規範的 AI 編程與營運 Agent（例如 Claude Code、Codex、Cursor 等）同時提供：

- 結構化的操作指引與保安護欄（`SKILL.md` + `references/api-reference.md`）
- 零第三方依賴的 Python 3.9+ 獨立 CLI（`scripts/mosona_cli.py`），涵蓋全部 Automation API 端點，並統一輸出結構化 JSON 與明確結束碼

-----

## 安裝方式

### 安裝為 Agent Skill

透過 Skills CLI 一鍵安裝至你的 AI Agent：

```bash
npx skills add mosona-labs/mosona-manager-skill
```

### 複製儲存庫作本地 CLI 或自訂工作流

亦可直接從 GitHub 複製使用：

```bash
git clone https://github.com/mosona-labs/mosona-manager-skill.git
cd mosona-manager-skill
```

### 儲存庫結構

| 路徑 | 用途 |
| --- | --- |
| `SKILL.md` | Agent Skill 指令、常用命令速查表與安全操作規範。 |
| `scripts/mosona_cli.py` | 零依賴 Python 3.9+ CLI，封裝全部 `/api/v1/automation` 端點。 |
| `references/api-reference.md` | 面向 Agent 的精簡端點、作用域、參數與告警範圍參考。 |
| `tests/test_mosona_cli.py` | 涵蓋所有 CLI 子命令與 API 契約的單元測試。 |

-----

## 環境要求與設定

- **Python 3.9+**（只使用標準函式庫，無須 `pip install` 任何第三方套件）
- Mosona Manager Hub 位址，以及於 Web 介面 **Security → API Keys** 建立的個人 API Key（`msk_...`）

支援透過環境變數或全域參數設定連線：

| 設定項 | 環境變數 | 全域參數 | 說明 |
| --- | --- | --- | --- |
| Hub 位址 | `MOSONA_URL`（或 `MOSONA_BASE_URL`） | `--url` | 主 Hub 位址，例如 `https://mosona.example.com` |
| API Key | `MOSONA_API_KEY` | `--api-key` | 個人 API Key（`msk_...`） |
| 請求逾時 | — | `--timeout` | HTTP 逾時秒數（預設 `30`） |
| 略過 TLS 驗證 | — | `--insecure` | 只限本地自簽開發環境 |
| 緊湊輸出 | — | `--compact` | 輸出單行緊湊 JSON（預設縮排格式化） |

```bash
export MOSONA_URL="https://mosona.example.com"
export MOSONA_API_KEY="msk_your_api_key_here"

# 檢查 Hub 連線是否正常（無須 API Key）
python3 scripts/mosona_cli.py ping
```

> **最小權限建議**：若 Agent 只用於巡檢與故障排查，建議只授予**唯讀作用域**（`server:read`、`monitor:read`、`category:read`、`alert:read`）。只有在明確需要 Agent 變更基礎設施時，才授予寫入作用域（`server:create`、`server:update`、`server:delete`、`alert:write`），並在固定出口 IP 環境下配合 IP 白名單使用。

-----

## CLI 命令參考

隨時可執行 `python3 scripts/mosona_cli.py <resource> <action> --help` 檢視完整參數說明。

### 連線測試

```bash
# GET /api/ping（無須 API Key）
python3 scripts/mosona_cli.py ping
```

---

### 伺服器管理（`server`）

#### 列出伺服器（`server:read`）

```bash
# 取得首頁（最多 50 台）
python3 scripts/mosona_cli.py server list

# 從指定游標繼續翻頁
python3 scripts/mosona_cli.py server list --cursor 42

# 自動翻頁拉取全部伺服器，並傳回 total 與 pages_fetched
python3 scripts/mosona_cli.py server list --all
```

#### 取得伺服器詳情（`server:read`）

```bash
python3 scripts/mosona_cli.py server get 42
```

#### 建立伺服器（`server:create`）

`--mode` 支援 `0`/`ssh`、`1`/`active`/`active-agent`、`2`/`passive`/`passive-agent`。

```bash
# 被動 Agent（傳回 id、hub、enroll_token）
python3 scripts/mosona_cli.py server create \
  --name "Edge JP" \
  --category-id 1 \
  --mode passive \
  --allow-monitor

# 主動 Agent（傳回 id、host、port、agent_uid、base64 public_key）
python3 scripts/mosona_cli.py server create \
  --name "Worker EU" \
  --category-id 1 \
  --mode active \
  --address 10.0.1.20 \
  --port 9000 \
  --allow-monitor

# SSH 模式（使用團隊密鑰；若使用密碼請優先透過 --password-env 傳入）
python3 scripts/mosona_cli.py server create \
  --name "DB Primary" \
  --category-id 1 \
  --mode ssh \
  --address 10.0.1.10 \
  --port 22 \
  --username root \
  --key-id 3 \
  --allow-monitor
```

`server create` 亦支援以下可選參數：

- 布林開關（均支援 `--<flag>` 與 `--no-<flag>`）：`--allow-monitor`、`--allow-terminal`、`--public-visible`、`--auto-renew`
- 中繼資料與計費：`--weight`、`--note`、`--note-public`、`--provider`、`--cycle`、`--start-time`、`--end-time`、`--amount`
- 網絡中繼資料：`--bandwidth`、`--traffic`、`--traffic-type`
- SSH 認證與主機信任：`--password-env <ENV_VAR>`（建議）、`--password`、`--key-id`、`--host-key`

#### 更新伺服器中繼資料（`server:update`）

未傳入的參數保持原值，最少須提供 `--name`、`--category`、`--weight`、`--note`、`--allow-monitor` 或 `--no-allow-monitor` 其中一項：

```bash
python3 scripts/mosona_cli.py server update 42 \
  --name "Production EU" \
  --allow-monitor \
  --weight 10 \
  --note "Primary node"
```

#### 刪除伺服器（`server:delete`）

```bash
python3 scripts/mosona_cli.py server delete 42
```

---

### 監察查詢（`monitor`，須 `monitor:read`）

```bash
# 列出全部受監察伺服器與最新狀態快照
python3 scripts/mosona_cli.py monitor list

# 檢視受監察伺服器詳情與資料過期旗標（stale）
python3 scripts/mosona_cli.py monitor get 42

# 檢視歷史圖表指標（--time-frame 支援 1h、12h、24h、7d、30d、180d、365d，預設 1h）
python3 scripts/mosona_cli.py monitor chart 42 --time-frame 24h

# 檢視最新即時狀態快照
python3 scripts/mosona_cli.py monitor realtime 42
```

---

### 分類查詢（`category`，須 `category:read`）

```bash
# 列出團隊下的全部分類（建立或搬移伺服器前用於查詢 category_id）
python3 scripts/mosona_cli.py category list
```

---

### 告警規則管理（`alert`）

#### 檢視告警規則與設定項（`alert:read`）

```bash
python3 scripts/mosona_cli.py alert list
```

#### 設定伺服器或團隊預設告警（`alert:write`）

必須二選一指定 `--server-id <id>` 或 `--team-default`（`-1`）。配合 `--team-default` 時可加上 `--override` 同步覆寫現有伺服器規則：

```bash
# 針對單台伺服器
python3 scripts/mosona_cli.py alert set \
  --server-id 42 \
  --item cpu_usage \
  --threshold 85 \
  --for-duration 10

# 設定團隊預設規則並覆寫現有伺服器
python3 scripts/mosona_cli.py alert set \
  --team-default \
  --item memory_usage \
  --threshold 90 \
  --for-duration 5 \
  --override
```

#### 刪除告警規則（`alert:write`）

```bash
# 刪除單台伺服器告警
python3 scripts/mosona_cli.py alert delete --server-id 42 --item cpu_usage

# 刪除團隊預設告警並同步刪除所有伺服器的對應規則
python3 scripts/mosona_cli.py alert delete --team-default --item memory_usage --override
```

-----

## 輸出格式與結束碼

所有命令成功時均會將結構化 JSON 輸出至 `stdout`，失敗時則將結構化 JSON 錯誤輸出至 `stderr`：

```json
{
  "ok": false,
  "error": "HTTP 403 Forbidden: API key permission denied",
  "http_status": 403,
  "response": {
    "code": "forbidden",
    "msg": "API key permission denied"
  }
}
```

| 結束碼 | 含義 |
| --- | --- |
| `0` | 執行成功（`stdout` 輸出 JSON 回應）。 |
| `1` | HTTP 或 API 傳回錯誤（`stderr` 包含 `http_status` 與 `response`）。 |
| `2` | CLI 參數無效或缺少設定（`MOSONA_URL`／`MOSONA_API_KEY`）。 |
| `3` | 網絡錯誤或請求逾時。 |

-----

## 內置 Agent 保安規範

`SKILL.md` 為 AI Agent 訂立了五項內置操作護欄：

1. **保護敏感憑證**：切勿無必要地回顯或印出 `MOSONA_API_KEY`、SSH 密碼或 `enroll_token`；建立 SSH 伺服器時優先使用 `--password-env` 而非明文 `--password`。
2. **破壞性操作先確認**：執行 `server delete`、`alert delete` 或帶 `--team-default --override` 的批次覆寫前，除非用戶已明確指定目標 ID 與範圍，否則先向用戶確認。
3. **嚴格核驗 SSH 主機密鑰（HTTP `409`）**：首次建立 SSH 伺服器未提供 `--host-key` 時，將傳回的 `fingerprint` 展示給用戶，待用戶與目標主機核對後再附帶 `--host-key` 重試，絕不盲目信任未經驗證或已變更的主機密鑰。
4. **先查詢 ID 再寫入**：建立或修改伺服器前先執行 `category list` 取得有效 `category_id`；設定告警前先執行 `alert list` 檢查合法的 `item_configs` 範圍。
5. **清晰回報權限與 IP 錯誤**：明確區分 `401`（`invalid_api_key`）、`403`（`forbidden`／`ip_not_allowed`）與 `503`（`init_required`），方便營運人員快速排查密鑰作用域、團隊角色或 IP 白名單問題。

-----

## 執行單元測試

儲存庫使用 Python 內置 `unittest` 提供完整的單元測試，涵蓋所有 CLI 子命令與 API 契約：

```bash
python3 -m unittest discover -s tests -v
```
