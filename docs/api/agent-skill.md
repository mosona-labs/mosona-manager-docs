# AI Agent Skill

[`mosona-manager-skill`](https://github.com/mosona-labs/mosona-manager-skill) is the official AI Agent Skill and zero-dependency Python 3 CLI for operating Mosona Manager through its [Automation API](/docs/api/automation-api) (`/api/v1/automation`).

It gives AI coding and ops agents (such as Claude Code, Codex, Cursor, and other tools supporting the Skills standard) both:

- Structured instructions and safety guardrails (`SKILL.md` + `references/api-reference.md`)
- A standalone Python 3.9+ CLI (`scripts/mosona_cli.py`) covering every Automation API endpoint with predictable JSON output and exit codes

-----

## Installation

### Install as an Agent Skill

Install directly into your AI agent using the Skills CLI:

```bash
npx skills add mosona-labs/mosona-manager-skill
```

### Clone for Local CLI or Custom Workflows

You can also clone the repository from GitHub directly:

```bash
git clone https://github.com/mosona-labs/mosona-manager-skill.git
cd mosona-manager-skill
```

### Repository Structure

| Path | Purpose |
| --- | --- |
| `SKILL.md` | Agent skill instructions, command cheatsheet, and safety guardrails. |
| `scripts/mosona_cli.py` | Zero-dependency Python 3.9+ CLI wrapping every `/api/v1/automation` endpoint. |
| `references/api-reference.md` | Concise endpoint, scope, parameter, and alert range reference for agents. |
| `tests/test_mosona_cli.py` | Unit tests verifying all CLI subcommands and API contracts. |

-----

## Prerequisites & Configuration

- **Python 3.9+** (standard library only — no `pip install` or third-party dependencies required)
- A Mosona Manager Hub URL and a personal API key (`msk_...`) created in **Security → API Keys**

Configure connection settings via environment variables or global CLI flags:

| Setting | Environment Variable | Global Flag | Description |
| --- | --- | --- | --- |
| Hub URL | `MOSONA_URL` (or `MOSONA_BASE_URL`) | `--url` | Main Hub origin, e.g. `https://mosona.example.com` |
| API Key | `MOSONA_API_KEY` | `--api-key` | Personal API key (`msk_...`) |
| Request timeout | — | `--timeout` | HTTP timeout in seconds (default `30`) |
| Skip TLS verification | — | `--insecure` | Self-signed development instances only |
| Compact output | — | `--compact` | Single-line JSON instead of pretty-printed JSON |

```bash
export MOSONA_URL="https://mosona.example.com"
export MOSONA_API_KEY="msk_your_api_key_here"

# Verify Hub connectivity (does not require an API key)
python3 scripts/mosona_cli.py ping
```

> **Tip — Least-Privilege Keys for Agents**: Create a **read-only** API key (`server:read`, `monitor:read`, `category:read`, `alert:read`) for diagnostic or inspection agents. Only grant write scopes (`server:create`, `server:update`, `server:delete`, `alert:write`) when the agent is explicitly intended to modify infrastructure, and pair write keys with an IP allowlist when running from fixed hosts.

-----

## CLI Command Reference

Run `python3 scripts/mosona_cli.py <resource> <action> --help` at any time to inspect all options.

### Connectivity

```bash
# GET /api/ping (no API key required)
python3 scripts/mosona_cli.py ping
```

---

### Servers

#### List Servers (`server:read`)

```bash
# First page (up to 50 servers)
python3 scripts/mosona_cli.py server list

# Continue from a cursor
python3 scripts/mosona_cli.py server list --cursor 42

# Automatically fetch all pages and return total & pages_fetched
python3 scripts/mosona_cli.py server list --all
```

#### Get Server Details (`server:read`)

```bash
python3 scripts/mosona_cli.py server get 42
```

#### Create Server (`server:create`)

`--mode` accepts `0`/`ssh`, `1`/`active`/`active-agent`, or `2`/`passive`/`passive-agent`.

```bash
# Passive Agent (returns id, hub, enroll_token)
python3 scripts/mosona_cli.py server create \
  --name "Edge JP" \
  --category-id 1 \
  --mode passive \
  --allow-monitor

# Active Agent (returns id, host, port, agent_uid, base64 public_key)
python3 scripts/mosona_cli.py server create \
  --name "Worker EU" \
  --category-id 1 \
  --mode active \
  --address 10.0.1.20 \
  --port 9000 \
  --allow-monitor

# SSH with team SSH key (prefer --password-env over --password when using passwords)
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

Additional supported flags on `server create`:

- Boolean flags (all support `--<flag>` and `--no-<flag>`): `--allow-monitor`, `--allow-terminal`, `--public-visible`, `--auto-renew`
- Metadata & billing: `--weight`, `--note`, `--note-public`, `--provider`, `--cycle`, `--start-time`, `--end-time`, `--amount`
- Network metadata: `--bandwidth`, `--traffic`, `--traffic-type`
- SSH auth & trust: `--password-env <ENV_VAR>` (recommended), `--password`, `--key-id`, `--host-key`

#### Update Server Metadata (`server:update`)

Omitted flags retain their current values. Pass at least one of `--name`, `--category`, `--weight`, `--note`, `--allow-monitor`, or `--no-allow-monitor`:

```bash
python3 scripts/mosona_cli.py server update 42 \
  --name "Production EU" \
  --allow-monitor \
  --weight 10 \
  --note "Primary node"
```

#### Delete Server (`server:delete`)

```bash
python3 scripts/mosona_cli.py server delete 42
```

---

### Monitoring (`monitor:read`)

```bash
# All monitored servers + latest status map
python3 scripts/mosona_cli.py monitor list

# Monitored server info & staleness flag
python3 scripts/mosona_cli.py monitor get 42

# Historical chart data (--time-frame: 1h, 12h, 24h, 7d, 30d, 180d, 365d; default 1h)
python3 scripts/mosona_cli.py monitor chart 42 --time-frame 24h

# Latest real-time status snapshot
python3 scripts/mosona_cli.py monitor realtime 42
```

---

### Categories (`category:read`)

```bash
# List team categories (useful before creating or moving servers)
python3 scripts/mosona_cli.py category list
```

---

### Alerts

#### List Alerts & Item Configs (`alert:read`)

```bash
python3 scripts/mosona_cli.py alert list
```

#### Set Server or Team-Default Alert (`alert:write`)

Specify either `--server-id <id>` or `--team-default` (`-1`). Add `--override` (only valid with `--team-default`) to apply the rule to existing servers as well:

```bash
# Specific server
python3 scripts/mosona_cli.py alert set \
  --server-id 42 \
  --item cpu_usage \
  --threshold 85 \
  --for-duration 10

# Team default + override existing servers
python3 scripts/mosona_cli.py alert set \
  --team-default \
  --item memory_usage \
  --threshold 90 \
  --for-duration 5 \
  --override
```

#### Delete Alert (`alert:write`)

```bash
# Specific server
python3 scripts/mosona_cli.py alert delete --server-id 42 --item cpu_usage

# Team default + delete matching rules on existing servers
python3 scripts/mosona_cli.py alert delete --team-default --item memory_usage --override
```

-----

## Output Format & Exit Codes

Every command prints structured JSON to `stdout` on success, and structured JSON errors to `stderr` on failure:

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

| Exit Code | Meaning |
| --- | --- |
| `0` | Success (`stdout` contains JSON response). |
| `1` | HTTP or API error (`stderr` contains `http_status` and `response`). |
| `2` | Invalid CLI arguments or missing configuration (`MOSONA_URL` / `MOSONA_API_KEY`). |
| `3` | Network error or request timeout. |

-----

## Built-in Agent Safety Rules

`SKILL.md` instructs AI agents to follow five operational guardrails when operating your Hub:

1. **Secret hygiene**: Never echo or print `MOSONA_API_KEY`, SSH passwords, or `enroll_token` values unnecessarily, and always prefer `--password-env` over `--password` on the command line.
2. **Confirm destructive changes**: Always confirm the target server ID or team scope with the user before running `server delete`, `alert delete`, or `--team-default --override` operations.
3. **Verify SSH host keys (HTTP `409`)**: When creating an SSH server without `--host-key`, present the returned `fingerprint` to the user for verification against the target host before re-running with `--host-key`. Never blindly trust an unverified or changed host key.
4. **Discover IDs before writing**: Query `category list` to obtain valid `category_id` values and `alert list` to inspect valid `item_configs` bounds before mutating resources.
5. **Surface permission and IP errors clearly**: Distinguish `401` (`invalid_api_key`), `403` (`forbidden` / `ip_not_allowed`), and `503` (`init_required`) so operators can fix key scopes, team roles, or IP allowlists quickly.

-----

## Running Skill Unit Tests

The repository includes a unit test suite covering all CLI subcommands and API contracts using Python's built-in `unittest` module:

```bash
python3 -m unittest discover -s tests -v
```
