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

| Method & Path | Description & Response Shape |
| :--- | :--- |
| `GET /api/v1/health` | Health check → `{ ok, status, apiVersion, runtimeVersion }` |
| `GET /api/v1/flows` | List saved flows → `{ items: [...] }` |
| `GET /api/v1/flows/{flowId}` | Get single flow → `{ flow, revision, savedAt }` |
| `POST /api/v1/flows/save` | Validate and save a flow (returns `422 VALIDATION_FAILED` without writing if any error-level issue exists) |
| `POST /api/v1/flows/dry-run` | Validate a flow without executing (auto-fills omitted `revision`/`createdAt`/`updatedAt`) |
| `POST /api/v1/runs` | Start a run (`mode`: `"run"` or `"test"`; `Idempotency-Key` supported; `options.runInPip` & `options.pipMode`: `"desktop"` \| `"session"`) → `202 { runId, status, flowId, revision, runInPip, pipMode }` |
| `GET /api/v1/runs/{runId}` | Get run summary and step list → `{ run: { ... } }` |
| `POST /api/v1/runs/{runId}/cancel` | Stop an active run (idempotent) → `{ runId, status }` |
| `GET /api/v1/runs/{runId}/events?limit=100&cursor=...` | Paginated event stream → `{ runId, items, appliedLimit, maxLimit, clamped, nextCursor, hasMore }` |
| `GET /api/v1/runs/{runId}/outputs` | Aggregated outputs → `{ runId, outputs, count }` |
| `GET /api/v1/runs/{runId}/variables` | Live or aggregated variables → `{ runId, status, live, variables }` |
| `GET /api/v1/runs/{runId}/steps/{nodeId}` | Single-step summary, outputs, and events (`404 STEP_NOT_FOUND` if absent) |

Unknown `/api/v1/runs/{runId}/<unknown>` paths return `404 RUN_SUBRESOURCE_NOT_FOUND` (distinct from `RUN_NOT_FOUND`).
