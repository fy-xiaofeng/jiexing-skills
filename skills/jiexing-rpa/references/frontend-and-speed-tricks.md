# Frontend Inspection & Fast-Resolution Reference Tricks

> **Usage Note**: Treat these techniques as **optional reference patterns** to inspire faster, cleaner solutions—not mandatory rules. Choose whichever method is simplest and safest for the current task.
>
> **Compliance & Scope Guardrail (Important)**:
> - Any network inspection, endpoint reading, or direct `fetch` technique below is strictly intended for **publicly accessible web pages** or **authorized internal / self-owned systems and user-owned data**.
> - Always respect website Terms of Service, `robots.txt`, authentication boundaries, and gentle human-paced request rates.
> - **Never** use these techniques to bypass anti-bot protections, CAPTCHAs, paywalls, or access controls, or to harvest unauthorized third-party data.

---

## 1. One-Shot Click-Blocker Diagnostic (`elementFromPoint`)

When clicking a button does nothing, run a quick diagnostic via `eval_browser_js` instead of guessing why:

```js
(() => {
  const el = document.querySelector('YOUR_SELECTOR');
  if (!el) return { found: false };
  el.scrollIntoView({ block: 'center', inline: 'center' });
  const r = el.getBoundingClientRect();
  const cx = r.left + r.width / 2, cy = r.top + r.height / 2;
  const topEl = document.elementFromPoint(cx, cy);
  const cs = getComputedStyle(el);
  return {
    found: true,
    disabled: !!el.disabled || el.getAttribute('aria-disabled') === 'true',
    visible: r.width > 0 && r.height > 0 && cs.visibility !== 'hidden' && cs.display !== 'none',
    pointerEvents: cs.pointerEvents,
    coveredBy: topEl && !el.contains(topEl) ? { tag: topEl.tagName, id: topEl.id, cls: topEl.className } : null
  };
})()
```
- If `coveredBy` is non-null, a modal backdrop, toast, or sticky header is intercepting clicks—dismiss or scroll past it first.

---

## 2. Deep Query Across Shadow DOM & Same-Origin `iframe`s

Modern Web Components and nested admin frames hide elements from plain `document.querySelector`. A tiny recursive helper finds them in one shot:

```js
(() => {
  function queryDeep(sel, root = document) {
    const hit = root.querySelector(sel);
    if (hit) return hit;
    for (const el of root.querySelectorAll('*')) {
      if (el.shadowRoot) {
        const s = queryDeep(sel, el.shadowRoot);
        if (s) return s;
      }
      if (el.tagName === 'IFRAME') {
        try {
          if (el.contentDocument) {
            const f = queryDeep(sel, el.contentDocument);
            if (f) return f;
          }
        } catch {}
      }
    }
    return null;
  }
  const target = queryDeep('YOUR_SELECTOR');
  return target ? { found: true, text: target.innerText?.trim() } : { found: false };
})()
```

---

## 3. Reading Clean Data from Frontend Framework State (React / Vue)

When a table uses virtual scrolling, Canvas rendering, or truncated text cells, inspecting the mounted component's in-memory data (on public pages or your own web apps) can be cleaner and more accurate than scraping visible DOM text:

```js
(() => {
  const el = document.querySelector('YOUR_TABLE_OR_LIST_SELECTOR');
  if (!el) return { found: false };
  // Vue 3
  if (el.__vueParentComponent) {
    const ctx = el.__vueParentComponent.proxy || el.__vueParentComponent.props;
    return { framework: 'vue3', keys: Object.keys(ctx || {}).slice(0, 30) };
  }
  // Vue 2
  if (el.__vue__) {
    return { framework: 'vue2', keys: Object.keys(el.__vue__.$data || {}).slice(0, 30) };
  }
  // React Fiber / Props
  const reactKey = Object.keys(el).find(k => k.startsWith('__reactProps$') || k.startsWith('__reactFiber$'));
  if (reactKey) {
    return { framework: 'react', key: reactKey, propKeys: Object.keys(el[reactKey] || {}).slice(0, 30) };
  }
  return { found: true, framework: 'unknown' };
})()
```
- First list the top-level keys (small output), then project **only the exact fields you need** so you don't flood your context window.

---

## 4. Native Setter Injection for React / Vue Controlled Inputs

For single fields, `browser_type` or `browser_fill_form` is usually easiest. When batch-filling many controlled inputs via `eval_browser_js`, setting `el.value = '...'` directly is often ignored by React/Vue; use the native prototype setter + bubbling events instead:

```js
function setControlledValue(el, value) {
  const proto = el.tagName === 'TEXTAREA' ? HTMLTextAreaElement.prototype : HTMLInputElement.prototype;
  const setter = Object.getOwnPropertyDescriptor(proto, 'value')?.set;
  if (setter) setter.call(el, value);
  else el.value = value;
  el.dispatchEvent(new Event('input', { bubbles: true }));
  el.dispatchEvent(new Event('change', { bubbles: true }));
}
```

---

## 5. Observing Public / Authorized JSON Endpoints Instead of Clicking 50 Pages

> **Scope reminder**: Only apply this pattern to **publicly accessible pages** or **your own / explicitly authorized internal web systems**. Never use it to circumvent anti-scraping mechanisms, rate limits, or access controls.

When a public directory or internal admin table loads paginated JSON over XHR/Fetch:
1. Call `start_network_listen(urlPattern="/api/...")`.
2. Perform **one** normal pagination click or filter action in the UI.
3. Call `get_network_listen_data` to inspect the clean JSON schema, then `stop_network_listen`.
4. If the endpoint is a public or authorized internal API and you need multiple pages, you can fetch pages gently (e.g., with a 300–500 ms pause between pages) via `eval_browser_js` and write large JSON results directly to disk using `savePath` (avoiding context truncation):

```js
(async () => {
  const rows = [];
  for (let page = 1; page <= 5; page++) {
    const resp = await fetch(`/api/public/items?page=${page}&pageSize=50`, { credentials: 'same-origin' });
    if (!resp.ok) break;
    const json = await resp.json();
    const list = json?.data?.items || [];
    if (!list.length) break;
    rows.push(...list.map(x => ({ id: x.id, name: x.name, status: x.status })));
    await new Promise(r => setTimeout(r, 350)); // gentle pacing
  }
  return { count: rows.length, rows };
})()
```

---

## 6. Virtual-Scroll List Collection (When Only Visible Rows Exist in DOM)

Some modern lists only keep ~15 visible rows in the DOM at a time. If you need to read all rows from the rendered list:
1. Locate the real scrollable container (`el.scrollHeight > el.clientHeight`).
2. Step `scrollTop` by `Math.floor(el.clientHeight * 0.8)` with a short `150–250ms` settle pause.
3. Deduplicate rows into a `Map` by a stable key (e.g., row `data-key` or first-column ID) until `scrollTop` stops advancing.

---

## 7. Desktop & Hybrid Speed Tricks

- **Clipboard fast-paste over key-by-key typing**: For long paragraphs, multi-line text, or Chinese text in desktop apps (WeChat, DingTalk, ERP, Notepad), `clipboard_write(text)` + `desktop_keyboard(hotkey="Ctrl+V")` is ~20x faster and immune to IME garbling.
- **Hybrid UI + Python division of labor**: Use UI automation only for steps that truly require the GUI (opening views, clicking confirmations, exporting files). Do all heavy filtering, Excel merging, diffing, or report generation in Python/Node scripts or a Jiexing plugin.
- **Keep tool outputs lean**: In `eval_browser_js`, project only needed columns and slice previews (`.slice(0, 30)`). For large payloads (up to 16 MB), pass `savePath` to `eval_browser_js` so the full JSON is saved cleanly to disk without bloating your prompt context.
- **Full-page capture**: Pass `fullPage: true` to `browser_screenshot` (or `web.screenshot`) when you need an entire tall page in one image instead of stitching manual scrolls.
