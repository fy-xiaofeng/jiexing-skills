# Browser Automation & Data Extraction Playbook

This playbook provides **mental models, strategy ladders, and safety guardrails** for automating browsers and extracting data with **界行 (Jiexing)**. Treat these as heuristics—not rigid scripts—so you can choose the cleanest, most reliable approach for each real-world site.

---

## 0. Compliance & Authorization First (Hard Boundary)

Before choosing any direct API or scraping strategy, distinguish **data ownership and authorization**:

1. **Direct HTTP / API calls (`http.request`)**:
   - **Allowed**: Public open APIs, the user's own / company internal systems, or third-party SaaS APIs where the user holds explicit API credentials/authorization.
   - **Avoid**: Do **not** replay, reverse-engineer, or brute-force private/undocumented third-party backend APIs, crack request signatures, or extract cookies (`web.getCookies`) to mass-crawl unauthorized non-public data.
2. **Third-party platforms (e.g., e-commerce/ERP/SaaS portals the user legitimately logs into)**:
   - Operate strictly within **what the user's own logged-in account is authorized to view or export**.
   - Prefer **official export buttons** (`web.waitDownload`) or **normal browser page interaction / passive observation** at a polite, human-like pace rather than high-concurrency direct API scraping.
3. **Never bypass security gates or collect unauthorized PII**:
   - Never attempt to bypass CAPTCHAs, anti-bot challenges, paywalls, or access controls—pause with `system.prompt` so the user can complete login/verification manually.
   - Never scrape unauthorized personal sensitive information (PII) of third parties.
   - If data ownership or authorization is unclear, **ask the user to confirm** before building a direct-API or bulk-extraction workflow.

---

## 1. The 4-Tier Extraction Ladder (Pick the Best Fit)

Don't force every site into brittle DOM selectors. Inspect the page first, then pick the highest-leverage tier that fits the site and compliance boundary:

| Tier | Method | Best For | Jiexing Nodes |
| --- | --- | --- | --- |
| **T1 · Official Export** | Click the platform's own「导出 Excel/CSV」button | Admin portals, ERP, order/finance reports (most reliable & compliant) | `action.click` → `web.waitDownload` → `table.read` |
| **T2 · Authorized API / Passive Response** | Call documented/owned APIs, or passively observe JSON loaded across multiple pages during normal browsing | Open APIs, self-hosted backends, SPA tables whose responses load on pagination/scroll | `http.request` (authorized/public APIs) or non-blocking `web.startNetworkListen` → paginate/scroll → `web.getNetworkData` → `web.stopNetworkListen` |
| **T3 · Structured DOM / Page JS** | Batch-extract structured lists/tables in one shot | Standard web lists, dashboards, SPA pages with dynamic DOM | `action.getSimilarElements` or `web.evalJs` (return JSON array in one call) |
| **T4 · Visual & Multimodal** | Screenshot + structured LLM extraction or local OCR | Canvas charts/tables, custom webfont obfuscation, image prices, messy unstructured text | `web.screenshot` → `ai.chat` (`responseFormat: "json"`, `imageSource`) or `desktop_ocr_snapshot` |

> **Anti-pattern**: Stacking dozens of individual `action.getText` nodes to scrape a table. One `action.getSimilarElements` or one `web.evalJs` call is cleaner, faster, and far easier to maintain.

---

## 2. Browser Operation Heuristics (Resilient, Not Rigid)

- **Observe before guessing**: Probe live pages first with `page_snapshot`, `eval_browser_js`, `list_browser_tabs`, or `browser_screenshot` (none of these pollute Run History) before authoring selectors.
- **Wait for state, not arbitrary sleeps**: Prefer waiting for target elements, navigation load, network responses, or a `web.evalJs` condition rather than hardcoding long fixed delays.
- **Adapt pagination to the site**: Choose freely among clicking「下一页」, incrementing URL query params, scrolling to bottom (`window.scrollTo`) for infinite scroll, or using official export—whichever matches how the site actually works.
- **Stable selectors over fragile hashes**: Prefer semantic attributes (`data-testid`, `aria-label`, `name`, `role`, visible text, structural hierarchy) over auto-generated CSS-in-JS hashes (e.g., `.css-1x9k2a`).
- **Human-in-the-loop is first-class**: For QR login, 2FA, CAPTCHA, or irreversible actions (payments/deletions), insert `system.prompt` to let the user step in, then resume cleanly.
- **Polite pacing & fault isolation**: Add gentle pauses during multi-page or multi-account loops, and wrap per-item work in `control.try` (or `onError: "continue"`) + `system.log` so one anomalous item never aborts an entire batch.

---

## 3. Cross-Layer Composition Freedom

Jiexing is a full-stack local orchestrator—combine layers freely to find the shortest, cleanest solution:

- **Browser + Python (`python.task`)**: Extract raw page data with `web.evalJs` / `action.getSimilarElements` → clean, deduplicate, join, or compute metrics in Python → write Excel (`file.writeExcel`) or SQL (`plugin.database.sql`).
- **Browser + Multimodal AI (`ai.chat`)**: Capture messy text or `web.screenshot` (`dataUrl`) → send to user's configured `ai.openai` connection with `responseFormat: "json"` and a clear extraction prompt → use `{{variables.aiResult.data.*}}` downstream.
- **Multi-Account Browser Spaces**: Call `list_browser_profiles`, loop over built-in `variables.browserProfiles` with `control.forEach`, and use `action.switchBrowser(profileId: "{{variables.item.id}}", autoLaunch: true, autoClose: true)` to isolate each account cleanly.

---

## 4. Fast Iteration Without Polluting Flow List or Run History

- **Explore & interact freely**: Use `page_snapshot`, `browser_open`, `browser_click`, `browser_type`, `browser_scroll`, `eval_browser_js`, `browser_screenshot`, `list_browser_tabs`, `start_network_listen / get_network_listen_data / stop_network_listen`, `desktop_screenshot`, `desktop_mouse`, `desktop_keyboard`, or universal `exec_action(type, config)`—zero flow or run records created.
- **Test multi-step drafts in memory**: Always use `run_ephemeral_flow(flow, wait: true)` while iterating on selectors, pagination, or extraction logic, and `save_flow(..., dryRun: true)` to validate schemas—nothing is saved to the user's Flow List or Run History.
- **Deliver once, cleanly**: Only call `save_flow` after the workflow is verified and ready to hand over to the user.
