# Jiexing RPA Practical Cookbook & Reference Patterns

> **How to use this guide**: These are practical, field-tested **reference patterns**—not rigid mandates. Adapt freely to the page or app in front of you. When unsure where to start or when a step gets stuck, pick the closest pattern below and adjust the fields.

---

## 1. Quick Mode Decision Guide (Direct Tools vs. Flow vs. Plugin)

| User Goal | Recommended Approach | Why |
| :--- | :--- | :--- |
| One-off task ("check today's list", "click this and export") | Use flat MCP tools directly (`browser_*`, `desktop_*`, `exec_action`) | Fastest, zero clutter in Flow List / Run History |
| Repeatable or scheduled task ("run every morning at 9:00") | Test with `run_ephemeral_flow`, then save **once** via `save_flow` | Reusable, inspectable, schedulable |
| Complex data transform / crypto / 3rd-party REST API | Author a hot-reloadable Python plugin in `plugins/<id>/` | Clean code, zero brittle UI clicking |
| Multi-PC batch execution or remote monitoring | Use Cluster (Puppeteer/Puppet) tools & remote dispatch | Runs in parallel across machines |

---

## 2. Element Locating Ladder (Avoid Blind Retries)

When a selector or click fails **twice in a row**, consider stepping to the next layer instead of retrying the same guess:

### Web Pages
1. **Semantic / Anchor Search**: `browser_find_elements(query="Submit")` or `browser_find_elements(anchor="Order No", relation="rightOf")` — returns verified unique CSS selectors.
2. **Accessibility Tree**: `browser_ax_tree` — strips visual/CSS noise on complex SPAs (React/Vue/AntD/Element Plus).
3. **Numbered Visual Marks (SoM)**: `browser_screenshot(annotate=true)` — ideal for icon-only buttons; click by returned `marks` selector.
4. **DOM Diagnostic / JS**: Use `eval_browser_js` to inspect overlays, Shadow DOM, or iframes (see [frontend-and-speed-tricks.md](frontend-and-speed-tricks.md)).

### Windows Desktop Apps (WeChat, DingTalk, ERP, Excel, etc.)
1. **Window Focus**: `list_windows` → `focus_window(handle)` first so input lands on the right window.
2. **Native UI Tree (Preferred)**: `desktop_ui_tree` — returns exact `name`, `controlType`, `automationId`, and `center(x, y)`.
3. **Local Visual OCR**: `desktop_ocr_snapshot` — fallback when an app is custom-drawn / Canvas / game-like and exposes no UIA controls.
4. **Anchor Offset + Mouse**: Find a stable nearby label via UI tree or OCR, then click at a small `(dx, dy)` offset with `desktop_mouse`.

---

## 3. Common Gotchas & Recovery Hints (IF → THEN)

| Symptom / Situation | Suggested Recovery |
| :--- | :--- |
| **File upload button** opens a native Windows file dialog | Prefer `browser_upload_file(files=["C:\\path\\a.pdf"], selector="input[type=file]")` via CDP to bypass the OS dialog completely. |
| **Page is still loading / spinner visible** | Use `browser_wait(text=...)`, `browser_wait(textGone="Loading")`, or `browser_wait(selector=...)` instead of blind long sleeps. |
| **Typing into React/Vue input clears on submit** | Use `browser_type` or `browser_fill_form` (real input events) rather than setting `el.value = ...` directly. |
| **Typing long Chinese text in Desktop apps drops characters** | Use `clipboard_write(text)` followed by `desktop_keyboard(hotkey="Ctrl+V")`. |
| **A flow run stalls or hangs** | Call `stop_run(runId)` immediately → `get_run(runId)` to inspect the failing node → debug that single node with `run_node` (`recordRun: false`). |
| **Editing an already-saved flow** | Prefer `patch_flow(flowId, updateNodes?, addNodes?, removeNodeIds?)` rather than rewriting the entire JSON. |
| **Testing a draft flow** | Validate with `save_flow(..., dryRun: true)` or run in memory with `run_ephemeral_flow(flow, wait: true)`. Avoid saving `test_*` / `tmp_*` flows. |

---

## 4. Adaptable Minimal Flow JSON Skeletons

> **Key schema reminders** (full list in [node-cheatsheet.md](node-cheatsheet.md)):
> - Workflows have **no `edges` array** — execution order is defined by `position` (`0, 1, 2, ...`).
> - Control-block children (`control.forEach`, `control.if`, `control.tryCatch`) are referenced by their node IDs inside `*NodeIds` arrays.
> - Template expressions accept both `{{myVar}}` and `{{variables.myVar}}`.

### Skeleton A: Open Public Web Page → Fill Form → Wait & Screenshot
```json
{
  "schemaVersion": "1.1",
  "flowId": "web-form-example",
  "name": "Web Form Example",
  "nodes": [
    {
      "id": "n1",
      "type": "action.open",
      "name": "Open target URL",
      "enabled": true,
      "position": 0,
      "onError": "stop",
      "config": { "targetRef": "web:browser", "url": "https://example.com/form" }
    },
    {
      "id": "n2",
      "type": "action.input",
      "name": "Type keyword",
      "enabled": true,
      "position": 1,
      "onError": "stop",
      "config": {
        "targetRef": "web:browser",
        "selector": { "strategy": "css", "value": "input[name='q']" },
        "text": "jiexing",
        "clearFirst": true
      }
    },
    {
      "id": "n3",
      "type": "action.click",
      "name": "Click Search",
      "enabled": true,
      "position": 2,
      "onError": "stop",
      "config": {
        "targetRef": "web:browser",
        "selector": { "strategy": "css", "value": "button[type='submit']" }
      }
    },
    {
      "id": "n4",
      "type": "web.screenshot",
      "name": "Capture full result page",
      "enabled": true,
      "position": 3,
      "onError": "continue",
      "config": { "fullPage": true, "outputVariable": "shotPath" }
    }
  ]
}
```

### Skeleton B: Loop Over Browser Profiles (`control.forEach`)
```json
{
  "schemaVersion": "1.1",
  "flowId": "multi-profile-loop",
  "name": "Multi-Profile Loop",
  "nodes": [
    {
      "id": "loop1",
      "type": "control.forEach",
      "name": "Iterate browser profiles",
      "enabled": true,
      "position": 0,
      "onError": "continue",
      "config": {
        "itemsExpression": "{{browserProfiles}}",
        "itemVariable": "item",
        "bodyNodeIds": ["sw1", "open1"]
      }
    },
    {
      "id": "sw1",
      "type": "action.switchBrowser",
      "name": "Switch profile",
      "enabled": true,
      "position": 1,
      "onError": "stop",
      "config": { "profileId": "{{item.id}}", "autoLaunch": true, "autoClose": true }
    },
    {
      "id": "open1",
      "type": "action.open",
      "name": "Open dashboard",
      "enabled": true,
      "position": 2,
      "onError": "continue",
      "config": { "targetRef": "web:browser", "url": "https://example.com" }
    }
  ]
}
```

### Skeleton C: Non-Blocking Network Capture → AI Structured Extraction
```json
{
  "schemaVersion": "1.1",
  "flowId": "network-ai-extract",
  "name": "Network Capture & Extract",
  "nodes": [
    {
      "id": "net1",
      "type": "web.startNetworkListen",
      "name": "Start listening",
      "enabled": true,
      "position": 0,
      "onError": "stop",
      "config": { "urlPattern": "/api/public/list", "captureBody": true }
    },
    {
      "id": "open1",
      "type": "action.open",
      "name": "Open public page",
      "enabled": true,
      "position": 1,
      "onError": "stop",
      "config": { "targetRef": "web:browser", "url": "https://example.com/list" }
    },
    {
      "id": "net2",
      "type": "web.getNetworkData",
      "name": "Collect captured JSON",
      "enabled": true,
      "position": 2,
      "onError": "stop",
      "config": { "outputVariable": "capturedRequests" }
    },
    {
      "id": "net3",
      "type": "web.stopNetworkListen",
      "name": "Stop listening",
      "enabled": true,
      "position": 3,
      "onError": "continue",
      "config": {}
    }
  ]
}
```

### Skeleton D: Launch Windows Desktop App → Focus → Fast Clipboard Paste
```json
{
  "schemaVersion": "1.1",
  "flowId": "desktop-launch-example",
  "name": "Desktop Launch Example",
  "nodes": [
    {
      "id": "app1",
      "type": "desktop.app.launch",
      "name": "Launch Notepad",
      "enabled": true,
      "position": 0,
      "onError": "stop",
      "config": { "executable": "notepad.exe", "processRef": "windows:app" }
    },
    {
      "id": "clip1",
      "type": "action.input",
      "name": "Input text",
      "enabled": true,
      "position": 1,
      "onError": "stop",
      "config": {
        "targetRef": "windows:app",
        "selector": { "strategy": "role", "value": "Document" },
        "text": "Hello from Jiexing"
      }
    }
  ]
}
```
