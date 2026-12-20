# Jiexing MCP Tools & Local REST API Reference

Base URL: `http://127.0.0.1:18790`
Auth Header: `Authorization: Bearer <token>` (token stored in `%LOCALAPPDATA%\Jiexing\AutoRPA\api-token`)

## MCP Tools (`POST /mcp`)

| Tool | Purpose |
| :--- | :--- |
| `list_node_types` | List all registered built-in, action, and script plugin node types |
| `describe_node` | Inspect required fields, enums, and config schema for a specific node type |
| `list_connections` | List configured connections (MySQL, Postgres, SQL Server, SQLite, Feishu, DingTalk, HTTP) |
| `list_flows` | List saved workflows in the local workspace |
| `get_flow` | Fetch full workflow JSON and current `revision` before editing |
| `save_flow` | Validate and save a workflow draft (`flowId`, `name`, `nodes`, `revision`) |
| `delete_flow` | Delete a workflow by `flowId` |
| `run_flow` | Execute a flow; pass `wait: true` and `timeoutSec` to get final status + outputs in one call |
| `stop_run` | Cancel an active run immediately |
| `get_run_status` | Query run status and step summary |
| `get_run_log` | Fetch paginated run events and node outputs |
| `page_snapshot` | Capture current browser page structure via the Jiexing browser extension |
| `desktop_ocr_snapshot` | Run local PP-OCRv5 text recognition on a Windows window or screen |

## Local REST API (`/api/v1`)

| Method & Path | Description |
| :--- | :--- |
| `GET /api/v1/health` | Health check and runtime version |
| `GET /api/v1/flows` | List saved flows |
| `POST /api/v1/flows/save` | Validate and save a flow |
| `POST /api/v1/flows/dry-run` | Validate a flow without executing |
| `POST /api/v1/runs` | Start a run (`Idempotency-Key` header supported; accepts `options.runInPip` and `options.pipMode`) |
| `GET /api/v1/runs/{runId}` | Get run summary and step list |
| `POST /api/v1/runs/{runId}/cancel` | Stop an active run (idempotent) |
| `GET /api/v1/runs/{runId}/events?limit=100&cursor=...` | Paginated event stream (`limit` is clamped to `1..100` with `appliedLimit` & `maxLimit` echoed) |
| `GET /api/v1/runs/{runId}/outputs` | Aggregated `outputs` map keyed by `nodeId` |
| `GET /api/v1/runs/{runId}/variables` | Live variables (while running) or aggregated variable snapshot (after completion) |
| `GET /api/v1/runs/{runId}/steps/{nodeId}` | Single-step summary, latest `outputs`, and filtered `events` (`404 STEP_NOT_FOUND` if absent) |

Unknown `/api/v1/runs/{runId}/<unknown>` paths return `404 RUN_SUBRESOURCE_NOT_FOUND` (distinct from `RUN_NOT_FOUND`).
