# Jiexing Workflow Node Cheatsheet (Zero-Guessing Reference)

Use this cheatsheet to author valid `FlowDocument` nodes on the **first try** without wasting calls on `describe_node`.

## Core Rules
- **Node envelope**: `{ id, type, name, enabled: true, position: 0, onError: "stop" | "continue" | "retry_once", config: { ... } }` (no `edges` array; order = `position`, nested children live in control-node `*NodeIds` arrays).
- **Variable interpolation**: `{{variables.foo}}` or `{{variables.foo.bar}}`.
- **Direct output binding**: Setting `outputVariable: "x"` writes the node's primary output directly to `variables.x` (no extra `.value` wrapper).
- **Built-in runtime variable**: `variables.browserProfiles` (array of `{ id, name, browserType, userDataDir, startupUrl, notes }`).

---

## 1. Browser Navigation & Multi-Browser
| `type` | Key `config` Fields | Output / Gotcha |
| :--- | :--- | :--- |
| `action.open` | **`url`**, `targetRef: "web:browser"`, `timeoutMs?` (30000) | Opens new tab & waits for load. Satisfies self-contained web entry rule. |
| `action.navigate` | **`url`**, `targetRef: "web:browser"`, `timeoutMs?` (30000) | Navigates current tab (`action.nav` is alias). Satisfies web entry rule. |
| `action.newTab` / `action.closeTab` / `action.reload` / `action.back` / `action.forward` | `targetRef: "web:browser"`, `url?` (for `newTab`) | Standard tab lifecycle actions. |
| `action.switchBrowser` | `targetRef: "web:browser"`, **`profileId`** (or `browserBrand`: `"chrome"\|"edge"`), `autoLaunch?: true`, `autoClose?: true`, `windowTitleContains?` | Switches active browser target. In `control.forEach` over `variables.browserProfiles`, set `profileId: "{{variables.item.id}}"`, `autoLaunch: true`, `autoClose: true`. |

## 2. Browser Power & Data Extraction
| `type` | Key `config` Fields | Output (`variables.<outputVariable>`) & Gotcha |
| :--- | :--- | :--- |
| `web.evalJs` | **`code`** (JS function body with `return`), `world?: "MAIN"\|"ISOLATED"`, `paramsJson?`, `timeoutMs?` (15000), `outputVariable` (`"jsResult"`) | Writes returned JSON directly to `variables.<outputVariable>`. Supports `async/await`. Access `paramsJson` via `params` variable inside `code`. |
| `web.screenshot` | `savePath?`, `outputVariable` (`"screenshot"`) | `{ ok, dataUrl, path, url }`. Pass `{{variables.screenshot.dataUrl}}` straight into `ai.chat.imageSource`! |
| `web.switchTab` | **`matchBy`**: `"title"\|"url"\|"index"\|"tabId"`, **`keyword`**, `outputVariable?` (`"activeTab"`) | `{ ok, tabId, title, url }`. `index` is 1-based. |
| `web.getCookies` | `url?` (defaults to active tab), `includeValues?: true`, `outputVariable` (`"cookies"`) | `{ ok, count, cookies, cookieHeader }`. Only use for authorized/owned domains. |
| `web.waitDownload` | `filenamePattern?`, `timeoutMs?` (60000), `outputVariable` (`"downloadedFile"`) | `{ ok, path, filename, url, state }`. Automatically attaches to in-progress downloads started just before this node. |
| `web.startNetworkListen` | `urlPattern?: "*"`, `method?: "*"`, `resourceType?: "XHR,Fetch"`, `responsePattern?: "*"`, `captureBody?: true`, `maxRecords?: 500`, `outputVariable` (`"netListener"`) | **Non-blocking** background network capture (ext v0.2.3+). Immediately returns `{ ok, listenerId, tabId, active }`. Subsequent pagination/scroll/click nodes run freely while responses accumulate; auto-cleaned on run end/error. |
| `web.getNetworkData` | `listenerId?` (defaults to latest active), `clearAfterRead?: false`, `parseJson?: true`, `limit?`, `outputVariable` (`"netData"`) | Reads captured responses without stopping the listener: `{ ok, listenerId, active, count, items }`. Set `clearAfterRead: true` inside pagination loops to consume each page incrementally. JSON responses are parsed into `item.responseJson`. |
| `web.stopNetworkListen` | `listenerId?` (defaults to latest active), `parseJson?: true`, `outputVariable` (`"netResult"`) | Stops listener, detaches debugger, and returns `{ ok, listenerId, stopped, count, items }`. |
| `web.pageSnapshot` | `url?`, `maxElements?` (120), `includeElements?` (true), `outputPath?`, `outputVariable?` | If `url` is provided, also satisfies web entry rule. |
| `action.getSimilarElements` | `targetRef: "web:browser"`, **`selector`**, `fields: [{ name, source: "text"\|"href"\|"src"\|"attribute", attribute? }]`, `outputVariable` (`"items"`) | Writes **record array directly** to `variables.<outputVariable>`. Best for structured lists/tables. |
| `action.httpRequest` | `targetRef: "web:browser"`, `urlPattern: "*"`, `method: "*"`, `resourceType: "*"`, `waitMs: 15000`, `outputVariable` (`"response"`) | Passively listens for matching XHR/Fetch response in current tab. |

## 3. Element Interaction (Web & Windows)
Shared fields: `targetRef` (`"web:browser"` or `"windows:app"`), `selector: { target: "web"|"windows", strategy, value }`, `interactionMode?: "auto"|"software"|"hardware"`, `timeoutMs?: 15000`.
- Web `strategy`: `"css"` (preferred), `"xpath"`, `"role"`, `"text"`.
- Windows `strategy`: `"automationId"`, `"name"`, `"ocrText"` (PP-OCRv5), `"imageTemplate"` (CV Base64).

| `type` | Extra `config` Fields | Notes |
| :--- | :--- | :--- |
| `action.click` / `action.doubleClick` / `action.rightClick` / `action.hover` | *(shared fields)* | Waits for visibility & stability before acting. |
| `action.input` | **`text`** | Types into input/textarea *(NOTE: node type is `action.input`, NOT `action.type`; call `action.clear` first if needed)*. |
| `action.clear` / `action.check` / `action.uncheck` | *(shared fields only — NO `checked` field)* | Clears input, checks (`action.check`), or unchecks (`action.uncheck`) checkbox/radio. |
| `action.select` | **`value`** (or `label`) | Selects dropdown option. |
| `action.keyPress` | **`key`** (e.g. `"Enter"`, `"Control+A"`) | Sends keyboard shortcut *(NOTE: `action.keyPress`, NOT `action.pressKey`)*. |
| `action.scroll` | `direction: "down"\|"up"`, `amount?: 500` | Scrolls page or container. |
| `action.upload` | **`path`** (local absolute path; semicolon/newline separated for multiple files) | Uploads file(s) via CDP to `<input type="file">` or Vue/React upload button *(NOTE: `config.path`, NOT `filePath`)*. Error codes: `TARGET_DISABLED`, `ELEMENT_NOT_FOUND`, `FILE_NOT_FOUND`, `UPLOAD_CHOOSER_TIMEOUT`. Result `mode` (`direct_input` / `file_chooser_intercept`) is diagnostic only. |
| `action.getText` / `action.getAttribute` / `action.exists` | `attribute?` (for `getAttribute`), `outputVariable` | Primary string/boolean written directly to `variables.<outputVariable>`. |
| `action.wait` | **`durationMs`** (integer ms, e.g. `1500`) OR **`condition`** (expression). *(NOTE: `durationMs`, NOT `milliseconds`!)* | Pauses execution or waits for condition. |

## 4. Windows Desktop
| `type` | Key `config` Fields | Notes |
| :--- | :--- | :--- |
| `desktop.app.launch` | **`executable`**, `arguments?`, `workingDirectory?`, `processRef: "app"` | Required entry step for Windows workflows. |
| `desktop.app.attach` | `processRef: "app"`, `targetIdentity: { processName?, windowTitle? }`, `waitForWindowMs?: 5000` | Attaches to an already-running window. |
| `desktop.app.close` | `processRef: "app"`, `closeMode?: "app"`, `force?: true`, `ignoreIfNotRunning?: true` | Closes launched/attached desktop app. |
| `desktop.keyboard.type` | `processRef: "app"`, **`text`**, `intervalMs?: 30` | Types directly to active desktop app. |
| `desktop.wait` | `milliseconds: 1000` | Simple pause in ms. |

## 5. AI, Messaging & HTTP
| `type` | Key `config` Fields | Output & Gotcha |
| :--- | :--- | :--- |
| `ai.chat` | **`connectionId`** (`ai.openai` from `list_connections`), **`userPrompt`**, `systemPrompt?`, `responseFormat?: "text"\|"json"`, `imageSource?` (local path / URL / `data:image/...`, newline-separated up to 8), `model?`, `temperature?: 0.2`, `maxTokens?`, `timeoutMs?: 60000`, `outputVariable` (`"aiResult"`) | `{ ok, text, data, model, imageCount, usage }`. In `json` mode, `data` is already parsed into an object/array (`{{variables.aiResult.data.field}}`). |
| `message.send` | **`connectionRef`** *(NOTE: `connectionRef`, not `connectionId`!)*, **`content`**, `title?`, `target?` (required for `feishu.app`), `receiveIdType?`, `outputVariable?` | Sends via Feishu app, DingTalk bot, or Webhook connection. |
| `http.request` | **`method`** (`"GET"\|"POST"...`), **`url`**, `headers?`, `body?`, `contentType?`, `timeoutMs?: 30000`, `outputVariable` (`"apiResult"`) | `{ statusCode, ok, headers, value, text, json }` (`value` = `json ?? text`). Pass `variables.apiResult.json` (or `.value`) to `control.forEach`, not `variables.apiResult`. Only call public/authorized/owned APIs. |

## 6. Control Flow & Subflows
| `type` | Key `config` Fields | Gotcha |
| :--- | :--- | :--- |
| `trigger.manual` | `{}` | Default workflow entry node (`triggerNodeId`). |
| `control.if` | **`condition`** (or `left`/`operator`/`right`), **`thenNodeIds: [...]`**, `elseNodeIds: [...]` | Child node IDs must exist in `nodes[]`. |
| `control.forEach` | **`collection`** (array variable path, e.g. `"variables.items"` or `"variables.browserProfiles"`), `itemName: "item"`, `indexName?: "index"`, **`bodyNodeIds: [...]`** | Must point to an array (not an object). Access current item as `{{variables.item}}` or `{{variables.item.field}}`. |
| `control.loop` | **`times`** (integer), `indexName?: "index"`, **`bodyNodeIds: [...]`** | Fixed-count loop. |
| `control.while` | **`condition`**, `maxIterations?: 100`, **`bodyNodeIds: [...]`** | Always keep a safe `maxIterations`. |
| `control.try` | **`bodyNodeIds: [...]`**, `catchNodeIds: [...]`, `finallyNodeIds: [...]` | Inside `catchNodeIds`, `variables.error.code` and `variables.error.message` are available. |
| `control.break` / `control.continue` | `{}` | Must live inside a loop's `bodyNodeIds`. |
| `flow.call` | **`flowId`**, `inputs?: "{}"`, `outputVariable?: "subflowResult"` | Calls another saved flow (child flow can be saved with `allowPartialEntry: true`). |

## 7. Data, Files, SQL, Python & System
| `type` | Key `config` Fields | Output & Gotcha |
| :--- | :--- | :--- |
| `data.setVariable` | **`name`**, **`value`**, `valueType?: "auto"\|"string"\|"number"\|"boolean"\|"json"` | Writes `variables.<name>`. |
| `data.filter` / `data.transform` | **`input`**, `field`/`operator`/`value` (or `mappings`), **`output`** *(NOTE: `output`, not `outputVariable`!)* | Pure in-memory list filtering/mapping. |
| `table.read` | **`source`** (`.xlsx`/`.csv` path), `sheet?`, `range?`, **`output`** *(NOTE: `output`!)* | Reads spreadsheet into list of row objects. |
| `file.writeExcel` | **`path`**, **`rows`** (e.g. `"{{variables.items}}"`), `sheet?: "Sheet1"`, `append?: true`, `outputVariable?` | Writes list/object to `.xlsx` with auto column width. |
| `file.list` / `file.exists` / `file.readText` / `file.writeText` / `file.copy` / `file.move` / `file.delete` | **`path`**, `targetPath?` (copy/move), `pattern?` (list), `text?` (writeText), `outputVariable?` | Supports absolute paths or workspace-relative paths. |
| `plugin.database.sql` | **`connectionId`**, `mode: "query"\|"execute"`, **`sql`**, `parameters?` (object `:name`/`@name` or array `?`), `maxRows?: 1000`, `outputVariable` (`"rows"`) | `{ rows, count, affectedRows }`. Always use parameterized queries. |
| `python.task` | **`code`** (`def main(context): ...`), `inputMappings?`, `outputs?`, `timeoutMs?` | Upstream vars auto-injected in `context["variables"]`; return `dict`; raise `RuntimeError` to fail node. |
| `system.log` | `level: "info"\|"warn"\|"error"`, **`message`** | Logs message with `{{variables.*}}`. |
| `system.prompt` | `mode: "confirm"\|"input"`, **`title`**, **`message`**, `cancelAction: "abort"\|"continue"`, `outputVariable?` | Pauses for human login/CAPTCHA/approval. |
| `system.command` | `shell: "powershell"\|"cmd"`, **`command`**, `workingDirectory?`, `failOnNonZero?: true`, `outputVariable?` | `{ exitCode, ok, stdout, stderr }`. |
| `system.clipboard.get` / `system.clipboard.set` | `outputVariable` (get) / `text` (set) | Reads/writes Windows text clipboard. |
