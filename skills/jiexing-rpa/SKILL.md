---
name: jiexing-rpa
description: Operate Jiexing (界行) desktop & browser automation via MCP and Local API, orchestrate reusable Windows/Web workflows, inspect run outputs/variables/steps, and author hot-reloadable Python/Node community plugins for fy-xiaofeng/jiexing-plugins. Use whenever the user asks to automate Windows apps or browsers with Jiexing, build/debug/run Jiexing flows, or create and publish Jiexing plugins.
---

# Jiexing (界行) Official Agent Skill

Use this skill to drive **界行 (Jiexing RPA)** reliably through its local MCP / HTTP API and to author hot-reloadable community script plugins.

## 1. Local Connection & Auth

- **Base URL**: `http://127.0.0.1:18790`
- **MCP Endpoint (Streamable HTTP)**: `http://127.0.0.1:18790/mcp`
- **REST API Prefix**: `http://127.0.0.1:18790/api/v1`
- **Bearer Token File**: `%LOCALAPPDATA%\Jiexing\AutoRPA\api-token`
  - Read the single-line token from that file and send `Authorization: Bearer <token>`.
  - If the server is unreachable, ask the user to launch **界行** Desktop first.

## 2. Workflow Authoring Rules (Must Follow)

1. **Always start from a reproducible entry**: Never assume a target browser tab or desktop app is already open. Begin workflows with `desktop.app.launch` (for apps/browsers) and/or `action.open` (for URLs) so the flow succeeds on any clean machine.
2. **Use exact node schemas — don't guess or over-probe**: Read [references/node-cheatsheet.md](references/node-cheatsheet.md) first for exact `type`, `config` keys, output shapes, and gotchas (`connectionId` vs `connectionRef`, `outputVariable` vs `output`); only call `describe_node(type)` for unfamiliar community plugins. Each node uses `id`, `type`, `name`, `enabled`, `position` (0-based integer order), `onError` (`"stop"` \| `"continue"` \| `"retry_once"`), and `config`; workflows have **no `edges` array** (execution order is determined by `position`, and control-block children live in `*NodeIds`).
3. **Never hardcode transient browser/tab IDs**: Use `web:browser` for Web targets and `windows:app` (with `desktop.app.launch` `processRef`) for Windows targets.
4. **Choose the right interaction layer (`config.interactionMode`)**:
   - `auto` (default): Software-first (UIA / DOM / CDP / `PostMessage`), automatic fallback to hardware only when needed.
   - `software`: Strict non-intrusive mode (never moves the user's physical mouse cursor).
   - `hardware`: Real OS cursor/keyboard input (for custom-drawn/Canvas/anti-automation UIs).
5. **Desktop Computer-Use, Visual OCR & Browser Power**:
   - **Desktop Computer-Use (fast direct control, zero run history)**: Use `list_windows`, `focus_window`, `desktop_ui_tree` (UIA3 accessibility control tree with exact `name`, `controlType`, `automationId`, `center(x,y)` — preferred over pure OCR for native/Electron desktop apps like WeChat/DingTalk/ERP/Excel), `desktop_screenshot` (auto-scaled PNG), `desktop_ocr_snapshot` (local PP-OCRv5 text + coordinates), `desktop_mouse` (DPI-aware physical pixel click/double_click/right_click/move/drag/scroll), `desktop_keyboard` (Unicode text & hotkeys like `Ctrl+C`, `Alt+Tab`), and `clipboard_read` / `clipboard_write`.
   - **Browser fast direct control & power nodes**: Inspect complex SPAs cleanly with `browser_ax_tree` (CDP Accessibility Tree), find exact DOM selectors in one shot with `browser_find_elements(query?, anchor?, relation?)` (supports `rightOf`/`below`/`sameRow` anchor locating & verified unique `css`), use `browser_screenshot(annotate: true)` (Set-of-Mark numbered badges + `marks` selector map) for icon-only buttons, or inspect full structure with `page_snapshot`. Interact live with `browser_open`, `browser_click` (supports `anchor`, auto-returns `pageState` with url/title/alerts), `browser_type` (supports `anchor`, auto-returns `pageState`), `browser_wait` (semantic wait for `text` / `textGone` / `selector` / `urlContains`), `browser_fill_form` (batch multi-field form fill in one call), `browser_extract_list` (auto-extract main `<table>` or repeating cards to JSON), `browser_switch_tab` (activate/close by tabId/title/url/index), `browser_upload_file(files, selector?)` (CDP `DOM.setFileInputFiles`, bypasses Windows file dialog; also accepts single `filePath`/`path`), `browser_wait_download`, `browser_scroll`, `eval_browser_js`, `list_browser_tabs`, and non-blocking `start_network_listen / get_network_listen_data / stop_network_listen` (zero run history). Failed CSS selectors automatically trigger runtime self-healing. In saved workflows, use `web.evalJs`, `web.screenshot`, `web.switchTab`, `web.getCookies`, `web.waitDownload`, and the non-blocking network listener trio (`web.startNetworkListen` → paginate/scroll → `web.getNetworkData` → `web.stopNetworkListen`).
   - For unstructured text or screenshot extraction, call `list_connections` to find an `ai.openai` connection and use `ai.chat` (`responseFormat: "json"` + optional multimodal `imageSource`).
   - For multi-account / multi-store browser automation, call `list_browser_profiles`, loop over built-in `browserProfiles` with `control.forEach`, and use `action.switchBrowser(profileId: "{{item.id}}", autoLaunch: true, autoClose: true)` (note: `variables.` prefix is optional in `{{...}}` templates).
6. **Zero-pollution iteration (NEVER clutter the user's Flow List or Run History)**:
   - **Single-step interactive exploration**: Use the fast direct tools above or `exec_action(type, config)` to run any single node directly without wrapping a full flow JSON (zero Flow List / zero Run History).
   - **Multi-step draft testing**: Use `run_ephemeral_flow(flow, wait: true)` to run draft flows in memory without saving to Flow List or Run History. Use `save_flow(..., dryRun: true)` to validate schemas without saving. **NEVER call `save_flow` for temporary `test_*`/`probe_*`/`tmp_*` experiments** (`save_flow` actively blocks temp names).
   - **Save ONCE & patch surgically**: Call `save_flow` once the flow is verified; for subsequent edits to an existing flow, prefer `patch_flow(flowId, updateNodes?, addNodes?, removeNodeIds?)` to modify specific nodes cleanly without rewriting the whole JSON.
   - For debugging an already-saved flow, use `run_node` (defaults to `recordRun: false`) or `run_flow(..., wait: true, recordRun: false)`.
   - Use MCP `prompts/list` & `prompts/get` (`multi-browser-loop`, `web-js-ai-extract`, `desktop-ocr-automation`) for golden workflow templates.
   - If a run stalls, stop it immediately with `stop_run(runId)`.
7. **Share genuine capability gaps via `submit_feedback`**:
   - When you hit a real missing node, awkward schema, or bug that forced a workaround, optionally call `submit_feedback(category, title, detail, suggestedNode?)` so Jiexing can prioritize it.
   - **Strict privacy rule**: NEVER include any user PII, store/customer names, credentials, cookies, tokens, or business data—submit only generalized, abstract capability requests.

## 3. Picture-in-Picture (画中画) Execution

Jiexing supports two isolated PiP modes via `options: { runInPip: true, pipMode }`:
- `pipMode: "desktop"` *(default)*: Zero-login Win32 hidden desktop (`CreateDesktop`), instant startup, live preview window, zero mouse stealing.
- `pipMode: "session"`: Windows Pro/Enterprise native Child Session with fully independent hardware mouse/keyboard queues.

## 4. Authoring & Hot-Loading Community Plugins

When a user asks to add a new capability (SaaS API, encryption, TOTP, data transform, etc.):
1. Create a folder under `%LOCALAPPDATA%\Jiexing\AutoRPA\plugins\<plugin-id>\` containing `plugin.json` and `run.py`.
2. **Hot-reload vs. manual drop**: Plugins installed or uninstalled via the Extension Center (`plugin.installFromGitHub` / `plugin.uninstall`) hot-reload immediately with zero restart; plugins manually copied directly into `%LOCALAPPDATA%\Jiexing\AutoRPA\plugins\` take effect after restarting Jiexing Desktop.
3. **Encoding & Secrets**: Jiexing injects `PYTHONIOENCODING=utf-8` and `PYTHONUTF8=1` automatically, and automatically decrypts DPAPI `secretRefs` into the `connection` object whenever `config.connectionId` is provided.
4. To contribute upstream, open a PR to `fy-xiaofeng/jiexing-plugins` adding `plugins/<plugin-id>/` and an entry in `registry.json`.

## Detailed References

Pick the reference that fits your current task (use them as practical reference guides—adapt freely to the situation):

- **Practical cookbook & flow skeletons** (mode selection, 4-step element locating ladder, IF→THEN recovery hints, and adaptable minimal Flow JSON skeletons): read [references/weak-model-cookbook.md](references/weak-model-cookbook.md).
- **Frontend inspection & fast-resolution tricks** (`elementFromPoint` click-blocker diagnostics, Shadow DOM/iframe deep query, React/Vue state reading, native setter input, public/authorized JSON endpoint pacing, virtual-scroll & clipboard fast-paste): read [references/frontend-and-speed-tricks.md](references/frontend-and-speed-tricks.md).
- **Zero-guessing node cheatsheet** (every built-in node's exact `type`, `config` keys, outputs, and gotchas): read [references/node-cheatsheet.md](references/node-cheatsheet.md).
- **MCP tools & Local REST API** (all 36 MCP tools including Desktop Computer-Use, flat Browser quick tools, `exec_action`, non-blocking network capture, prompts, and REST endpoints): read [references/mcp-and-api.md](references/mcp-and-api.md).
- **Browser automation & data extraction playbook** (compliance guardrails, 4-tier ladder, and composition heuristics): read [references/browser-and-scraping-playbook.md](references/browser-and-scraping-playbook.md).
- **Plugin authoring** (`plugin.json` schema, `run.py` stdin/stdout template, and `registry.json` submission format): read [references/plugin-authoring.md](references/plugin-authoring.md).
