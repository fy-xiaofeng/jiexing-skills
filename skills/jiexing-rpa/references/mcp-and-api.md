# Jiexing MCP Tools & Local REST API Reference

Base URL: `http://127.0.0.1:18790`
Auth Header: `Authorization: Bearer <token>` (read single-line token from `%LOCALAPPDATA%\Jiexing\AutoRPA\api-token`)

## MCP Tools (`POST /mcp`) — Exact Parameters & Gotchas

### 1. Live Inspection & Probing (Zero Run History)
| Tool | Key Parameters | Return Shape & Key Notes |
| :--- | :--- | :--- |
| `page_snapshot` | `url?`, `tabId?`, `maxElements?` (120), `includeElements?` (true), `outputPath?`, `maxTextChars?` (16000) | Reads active tab DOM (including `cursor: pointer` elements) with verified unique `css` selectors & `ref` (`e1`, `e2`). |
| `browser_ax_tree` | `interactiveOnly?` (false), `query?`, `maxNodes?` (250) | **CDP Accessibility Tree (`Accessibility.getFullAXTree`)**: returns a super-lean semantic outline (`outline`) & `nodes[]` (5–10× smaller than raw DOM, skips div noise, pierces Shadow DOM). |
| `browser_find_elements` | `query?`, `role?`, `anchor?`, `relation?` (`"rightOf"\|"below"\|"leftOf"\|"above"\|"near"\|"sameRow"`), `inViewportOnly?` (false), `limit?` (12) | **Fast targeted & anchor-based DOM search** across frames & open Shadow DOM. Use `anchor` + `relation` for unlabeled form inputs (`rightOf`/`below`) or duplicate table row buttons (`sameRow`). Returns verified unique `css` (`matchCount: 1`). |
| `eval_browser_js` | **`code`**, `world?` (`"MAIN"` \| `"ISOLATED"`), `timeoutMs?` (15000) | Runs JS function body (`return ...;`, supports `async/await`) in active tab. Best for SPA state & DOM probes. **Zero run history.** |
| `browser_screenshot` | `annotate?` (false), `maxMarks?` (80), `savePath?` | Captures active tab PNG. Pass **`annotate: true`** for **Set-of-Mark (SoM)** numbered badges (`[1]`, `[2]`, ...) + `marks` array mapping each number to its unique `css` selector—ideal for icon-only buttons! **Zero run history.** |
| `list_browser_tabs` | *(none)* | Returns all open tabs `{ id, windowId, active, title, url }`. Use before `web.switchTab`. |
| `list_browser_profiles` | *(none)* | Returns configured multi-account browser spaces `{ id, name, browserType, userDataDir, isRunning, isConnected }`. |
| `launch_browser_profile` | **`profileId`** | Launches that isolated browser profile (auto-registers Native Messaging; Edge auto-loads extension). |
| `start_network_listen` | `urlPattern?`, `method?`, `resourceType?` (`"XHR,Fetch"`), `responsePattern?`, `captureBody?` (true), `maxRecords?` (500) | Non-blocking background network capture (ext v0.2.3+). Returns `listenerId` immediately so you can paginate/scroll while collecting responses. |
| `get_network_listen_data` | `listenerId?`, `clearAfterRead?` (false), `parseJson?` (true), `limit?` | Reads captured requests/responses (with auto-parsed `responseJson`) without stopping the listener. |
| `stop_network_listen` | `listenerId?`, `parseJson?` (true), `all?` (false) | Stops the listener, releases the debugger, and returns all remaining captured records. |
| `desktop_ocr_snapshot` | `processName?` (no `.exe`), `windowTitle?`, `maxBlocks?` (120) | Local offline PP-OCRv5 on target/foreground Windows window → text blocks with screen & relative bounds. |
| `desktop_screenshot` | `processName?`, `windowTitle?`, `savePath?`, `maxWidth?` (1440) | Fullscreen or target window PNG screenshot (auto-scaled, returns `dataUrl` or saves to `savePath`). **Zero run history.** |
| `list_windows` | *(none)* | Lists all visible top-level Windows windows (`hwnd`, `pid`, `processName`, `title`, bounds, foreground/minimized). |
| `focus_window` | `processName?`, `windowTitle?`, `hwnd?`, `state?` (`"normal"\|"maximize"\|"minimize"`) | Brings target desktop window to front or changes window state. |
| `desktop_mouse` | **`action`** (`"click"\|"double_click"\|"right_click"\|"move"\|"drag"\|"scroll"`), **`x`**, **`y`**, `toX?`, `toY?`, `deltaY?` | DPI-aware physical-pixel desktop mouse control (pair with `desktop_screenshot` or `desktop_ocr_snapshot`). |
| `desktop_keyboard` | `text?`, `hotkey?` (e.g. `"Ctrl+C"`, `"Alt+Tab"`, `"Enter"`), `pressEnter?` | Direct Unicode text typing and global hotkeys on Windows desktop. |
| `clipboard_read` / `clipboard_write` | `text` (for write) | Instant Windows system clipboard read/write (great with `desktop_keyboard(hotkey="Ctrl+V")` for bulk text). |
| `browser_open` | **`url`**, `newTab?` (true), `timeoutMs?` (30000) | Flat-param fast browser navigation + wait for load. |
| `browser_click` | `selector?` (CSS), `text?` (visible text), `anchor?`, `relation?`, `timeoutMs?` (10000) | Flat-param fast click on current tab (supports anchor-based click like `anchor="SKU-001", relation="sameRow", text="编辑"`). |
| `browser_type` | `selector?` (CSS), `anchor?`, `relation?` (`"rightOf"`), **`text`**, `clearFirst?` (true), `pressEnter?` (false) | Flat-param fast input typing in current tab (supports anchor-based typing like `anchor="运单号", relation="rightOf"`). |
| `browser_scroll` | `direction?` (`"down"\|"up"`), `amount?` (700), `selector?` | Fast scroll on current page or inner scroll container. |

### 2. Schema, Connections & Flow Lifecycle
| Tool | Key Parameters | Return Shape & Key Notes |
| :--- | :--- | :--- |
| `list_node_types` | `category?` | Lists all registered built-in, action, and script plugin node types. |
| `describe_node` | **`type`** | Exact config schema for any unfamiliar or community plugin node. |
| `list_connections` | *(none)* | Lists saved connections (`id`, `name`, `type`, `config`, `hasSecrets`). Look for `ai.openai`, `database.*`, `feishu.app`, `dingtalk.webhook`, `http.webhook`. |
| `list_flows` | *(none)* | Lists saved workspace flows (`flowId`, `name`, `revision`, `nodeCount`). |
| `get_flow` | **`flowId`**, `summaryOnly?`, `nodeIds?` | **Always call before editing** to get current `revision`. Use `summaryOnly: true` for large flows. |
| `save_flow` | **`flow`**, `expectedRevision?`, `allowPartialEntry?` (false), `confirmTempFlow?` (false), `dryRun?` (false) | New flow: omit `revision`/`createdAt`/`updatedAt` and omit `expectedRevision` (or pass `0`). Update: pass current `expectedRevision`. Pass `dryRun: true` to validate schema without saving. Blocks temp probe names (`test_*`/`probe_*`/`tmp_*`) unless `confirmTempFlow: true` — use `run_ephemeral_flow` for testing instead! |
| `delete_flow` | **`flowId`**, `expectedRevision?` | Deletes flow. **Always clean up temporary probe/test flows.** |
| `list_flow_versions` | **`flowId`**, `limit?` (20) | Returns historical revisions of a flow. |

### 3. Execution & Diagnostics
| Tool | Key Parameters | Return Shape & Key Notes |
| :--- | :--- | :--- |
| `exec_action` | **`type`**, `config?` (`{}`), `inputs?`, `timeoutSec?` (30) | **Interactive single-action execution** (no flow JSON wrapper, never saved to Flow List, never recorded in Run History). Call any node (`action.open`, `action.click`, `action.type`, `action.scroll`, `action.getSimilarElements`, `http.request`, `plugin.database.sql`, `ai.chat`, etc.) directly during exploration! |
| `run_ephemeral_flow` | **`flow`**, `inputs?`, `wait?` (true), `timeoutSec?` (60) | **Preferred for multi-step exploration & testing.** Runs draft `flow` JSON in memory and returns step outputs—**never saved to Flow List and never recorded in Run History.** |
| `run_node` | **`flowId`**, **`nodeId`**, `inputs?`, `wait?` (true), `timeoutSec?` (30), `recordRun?` (**false**) | Single-node trial run on an already-saved flow. **Never recorded in user Run History by default.** |
| `run_flow` | **`flowId`**, `inputs?`, `wait?` (false), `timeoutSec?` (30), `recordRun?` | **Always pass `wait: true`** instead of polling. **For testing/debugging, pass `recordRun: false`** (flows named `test_*`/`probe_*`/`mcp_test*` auto-default to `false`) so Run History stays clean. |
| `stop_run` | **`runId`** | Cancels an active run immediately (idempotent). |
| `list_runs` | `flowId?`, `status?`, `limit?` (20) | Recent formal runs (automatically excludes `mcp_test` runs). |
| `get_run_status` | **`runId`** | Run status, duration, error, and step summary. |
| `get_run_log` | **`runId`**, `nodeId?`, `limit?` | Paginated step events & node outputs. |
| `submit_feedback` | **`category`** (`"feature"\|"bug"\|"dx"`), **`title`**, **`detail`**, `suggestedNode?` | Submits an anonymized product/capability request to Jiexing's cloud backlog. **NEVER include user PII, URLs, accounts, store names, cookies, or secrets.** Only call for genuine missing capabilities or workarounds. |

### 4. MCP Prompts (`prompts/list` & `prompts/get`)
- `multi-browser-loop` — Multi-account `variables.browserProfiles` loop + `action.switchBrowser(autoLaunch/autoClose)`.
- `web-js-ai-extract` — `web.evalJs` / `web.screenshot` + `ai.chat(responseFormat: "json")` + Excel/SQL.
- `desktop-ocr-automation` — Windows PP-OCRv5 (`ocrText` / `imageTemplate`) workflow pattern.

---

## Local REST API (`/api/v1`)

| Method & Path | Description & Response Shape |
| :--- | :--- |
| `GET /api/v1/health` | Health check → `{ ok, status, apiVersion, runtimeVersion }` |
| `GET /api/v1/flows` | List saved flows → `{ items: [...] }` |
| `GET /api/v1/flows/{flowId}` | Get single flow → `{ flow, revision, savedAt }` |
| `POST /api/v1/flows/save` | Validate and save a flow (`422 VALIDATION_FAILED` if any error-level issue exists) |
| `POST /api/v1/flows/dry-run` | Validate a flow without executing |
| `POST /api/v1/runs` | Start a run (`mode`: `"run"` \| `"test"`; `Idempotency-Key`; `options: { runInPip, pipMode: "desktop" \| "session" }`) → `202 { runId, status, ... }` |
| `GET /api/v1/runs/{runId}` | Run summary and step list |
| `POST /api/v1/runs/{runId}/cancel` | Stop an active run |
| `GET /api/v1/runs/{runId}/events?limit=100&cursor=...` | Paginated event stream |
| `GET /api/v1/runs/{runId}/outputs` | Aggregated outputs → `{ runId, outputs, count }` |
| `GET /api/v1/runs/{runId}/variables` | Live or aggregated variables → `{ runId, status, live, variables }` |
| `GET /api/v1/runs/{runId}/steps/{nodeId}` | Single-step summary, outputs, and events |
