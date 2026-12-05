# AI Agent Skill

[`mosona-manager-skill`](https://github.com/mosona-labs/mosona-manager-skill) 是官方维护的 AI Agent Skill 与零依赖 Python 3 CLI，用于通过 [Automation API](/docs/api/automation-api)（`/api/v1/automation`）操作 Mosona Manager。

它为支持 Skills 规范的 AI 编程与运维 Agent（如 Claude Code、Codex、Cursor 等）同时提供：

- 结构化的操作指引与安全护栏（`SKILL.md` + `references/api-reference.md`）
- 零第三方依赖的 Python 3.9+ 独立 CLI（`scripts/mosona_cli.py`），覆盖全部 Automation API 接口，并统一输出结构化 JSON 与明确退出码

-----

## 安装方式

### 安装为 Agent Skill

通过 Skills CLI 一键安装到你的 AI Agent 中：

```bash
npx skills add mosona-labs/mosona-manager-skill
```

### 克隆仓库用于本地 CLI 或自定义脚本

也可以直接从 GitHub 克隆使用：

```bash
git clone https://github.com/mosona-labs/mosona-manager-skill.git
cd mosona-manager-skill
```

### 仓库结构

| 路径 | 作用 |
| --- | --- |
| `SKILL.md` | Agent Skill 指令、命令速查表与安全操作规范。 |
| `scripts/mosona_cli.py` | 零依赖 Python 3.9+ CLI，封装全部 `/api/v1/automation` 接口。 |
| `references/api-reference.md` | 面向 Agent 的精简接口、作用域、参数与告警范围参考。 |
| `tests/test_mosona_cli.py` | 覆盖所有 CLI 子命令与 API 契约的单元测试。 |

-----

## 环境要求与配置

- **Python 3.9+**（仅使用标准库，无需 `pip install` 任何第三方依赖）
- Mosona Manager Hub 地址，以及在 Web 界面 **Security → API Keys** 中创建的个人 API Key（`msk_...`）

支持通过环境变量或全局参数进行配置：

| 配置项 | 环境变量 | 全局参数 | 说明 |
| --- | --- | --- | --- |
| Hub 地址 | `MOSONA_URL`（或 `MOSONA_BASE_URL`） | `--url` | 主 Hub 地址，如 `https://mosona.example.com` |
| API Key | `MOSONA_API_KEY` | `--api-key` | 个人 API Key（`msk_...`） |
| 请求超时 | — | `--timeout` | HTTP 超时秒数（默认 `30`） |
| 跳过 TLS 校验 | — | `--insecure` | 仅限本地自签名开发环境 |
| 紧凑输出 | — | `--compact` | 输出单行紧凑 JSON（默认格式化缩进） |

```bash
export MOSONA_URL="https://mosona.example.com"
export MOSONA_API_KEY="msk_your_api_key_here"

# 检查 Hub 连通性（无需 API Key）
python3 scripts/mosona_cli.py ping
```

> **最小权限建议**：如果 Agent 仅用于巡检与故障排查，请仅授予**只读作用域**（`server:read`、`monitor:read`、`category:read`、`alert:read`）。仅在明确需要 Agent 变更资源时再授予写作用域（`server:create`、`server:update`、`server:delete`、`alert:write`），并在固定出口 IP 环境下配合 IP 白名单使用。

-----

## CLI 命令参考

随时可运行 `python3 scripts/mosona_cli.py <resource> <action> --help` 查看完整参数说明。

### 连通性检查

```bash
# GET /api/ping（无需 API Key）
python3 scripts/mosona_cli.py ping
```

---

### 服务器管理（`server`）

#### 获取服务器列表（`server:read`）

```bash
# 获取第一页（最多 50 台）
python3 scripts/mosona_cli.py server list

# 从指定游标继续翻页
python3 scripts/mosona_cli.py server list --cursor 42

# 自动翻页拉取全部服务器，并返回 total 与 pages_fetched
python3 scripts/mosona_cli.py server list --all
```

#### 获取服务器详情（`server:read`）

```bash
python3 scripts/mosona_cli.py server get 42
```

#### 创建服务器（`server:create`）

`--mode` 支持 `0`/`ssh`、`1`/`active`/`active-agent`、`2`/`passive`/`passive-agent`。

```bash
# 被动 Agent（返回 id、hub、enroll_token）
python3 scripts/mosona_cli.py server create \
  --name "Edge JP" \
  --category-id 1 \
  --mode passive \
  --allow-monitor

# 主动 Agent（返回 id、host、port、agent_uid、base64 public_key）
python3 scripts/mosona_cli.py server create \
  --name "Worker EU" \
  --category-id 1 \
  --mode active \
  --address 10.0.1.20 \
  --port 9000 \
  --allow-monitor

# SSH 模式（使用团队密钥；若使用密码请优先通过 --password-env 传入）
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

`server create` 还支持以下可选参数：

- 布尔开关（均支持 `--<flag>` 与 `--no-<flag>`）：`--allow-monitor`、`--allow-terminal`、`--public-visible`、`--auto-renew`
- 元数据与计费：`--weight`、`--note`、`--note-public`、`--provider`、`--cycle`、`--start-time`、`--end-time`、`--amount`
- 网络元数据：`--bandwidth`、`--traffic`、`--traffic-type`
- SSH 认证与主机信任：`--password-env <ENV_VAR>`（推荐）、`--password`、`--key-id`、`--host-key`

#### 更新服务器元数据（`server:update`）

未传入的参数保持原值，至少提供 `--name`、`--category`、`--weight`、`--note`、`--allow-monitor` 或 `--no-allow-monitor` 中的一项：

```bash
python3 scripts/mosona_cli.py server update 42 \
  --name "Production EU" \
  --allow-monitor \
  --weight 10 \
  --note "Primary node"
```

#### 删除服务器（`server:delete`）

```bash
python3 scripts/mosona_cli.py server delete 42
```

---

### 监控查询（`monitor`，需 `monitor:read`）

```bash
# 列出所有受监控服务器与最新状态快照
python3 scripts/mosona_cli.py monitor list

# 查看受监控服务器详情与数据过期标记（stale）
python3 scripts/mosona_cli.py monitor get 42

# 查看历史图表指标（--time-frame 支持 1h、12h、24h、7d、30d、180d、365d，默认 1h）
python3 scripts/mosona_cli.py monitor chart 42 --time-frame 24h

# 查看最新实时状态快照
python3 scripts/mosona_cli.py monitor realtime 42
```

---

### 分类查询（`category`，需 `category:read`）

```bash
# 列出团队下的所有分类（创建或迁移服务器前用于查询 category_id）
python3 scripts/mosona_cli.py category list
```

---

### 告警规则管理（`alert`）

#### 查看告警规则与配置项（`alert:read`）

```bash
python3 scripts/mosona_cli.py alert list
```

#### 设置服务器或团队默认告警（`alert:write`）

必须二选一指定 `--server-id <id>` 或 `--team-default`（`-1`）。搭配 `--team-default` 时可加 `--override` 同步覆盖已有服务器规则：

```bash
# 针对单台服务器
python3 scripts/mosona_cli.py alert set \
  --server-id 42 \
  --item cpu_usage \
  --threshold 85 \
  --for-duration 10

# 设置团队默认规则并覆盖现有服务器
python3 scripts/mosona_cli.py alert set \
  --team-default \
  --item memory_usage \
  --threshold 90 \
  --for-duration 5 \
  --override
```

#### 删除告警规则（`alert:write`）

```bash
# 删除单台服务器告警
python3 scripts/mosona_cli.py alert delete --server-id 42 --item cpu_usage

# 删除团队默认告警并同步删除所有服务器的对应规则
python3 scripts/mosona_cli.py alert delete --team-default --item memory_usage --override
```

-----

## 输出格式与退出码

所有命令在成功时将结构化 JSON 输出到 `stdout`，失败时将结构化 JSON 错误输出到 `stderr`：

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

| 退出码 | 含义 |
| --- | --- |
| `0` | 执行成功（`stdout` 输出 JSON 响应）。 |
| `1` | HTTP 或 API 返回错误（`stderr` 包含 `http_status` 与 `response`）。 |
| `2` | CLI 参数无效或缺少配置（`MOSONA_URL` / `MOSONA_API_KEY`）。 |
| `3` | 网络错误或请求超时。 |

-----

## 内置 Agent 安全规范

`SKILL.md` 为 AI Agent 设定了五条内置操作护栏：

1. **保护敏感凭据**：避免无必要地回显或打印 `MOSONA_API_KEY`、SSH 密码或 `enroll_token`；创建 SSH 服务器时优先使用 `--password-env` 而非明文 `--password`。
2. **破坏性操作先确认**：执行 `server delete`、`alert delete` 或带 `--team-default --override` 的批量覆盖前，除非用户已明确给出目标 ID 与范围，否则先向用户确认。
3. **严格核验 SSH 主机密钥（HTTP `409`）**：首次创建 SSH 服务器未提供 `--host-key` 时，将返回的 `fingerprint` 展示给用户，待用户与目标主机核对后再附带 `--host-key` 重试，绝不盲目信任未经验证或发生变更的主机密钥。
4. **先发现 ID 再写入**：创建或修改服务器前先调用 `category list` 获取合法 `category_id`；配置告警前先调用 `alert list` 检查合法的 `item_configs` 范围。
5. **清晰反馈权限与 IP 错误**：明确区分 `401`（`invalid_api_key`）、`403`（`forbidden` / `ip_not_allowed`）与 `503`（`init_required`），方便运维人员快速排查密钥作用域、团队角色或 IP 白名单问题。

-----

## 运行单元测试

仓库使用 Python 内置 `unittest` 提供了完整的单元测试，覆盖所有 CLI 子命令与 API 契约：

```bash
python3 -m unittest discover -s tests -v
```
