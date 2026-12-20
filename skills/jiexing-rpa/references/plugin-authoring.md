# Jiexing Community Script Plugin Authoring Guide

Community plugins extend Jiexing with zero C# compilation. Each plugin is a self-contained folder with `plugin.json` + `run.py` (Python 3) or `run.js` (Node.js).

## 1. Directory Layout

Local user install path (auto-discovered on startup; Extension Center installs/uninstalls hot-reload immediately without restart, while manual folder copies require restarting Jiexing Desktop):
```text
%LOCALAPPDATA%\Jiexing\AutoRPA\plugins\<plugin-id>\
  ├── plugin.json
  └── run.py
```

Community repository path (`fy-xiaofeng/jiexing-plugins`):
```text
plugins/<plugin-id>/
  ├── plugin.json
  └── run.py
registry.json
```

## 2. `plugin.json` Contract

The Flow Editor automatically renders an RJSF configuration form and variable picker from `config.properties` and `ui`:

```json
{
  "actionId": "plugin.example.slugify",
  "version": "1.0.0",
  "author": "YourName",
  "runtime": "python",
  "entry": "run.py",
  "display": {
    "name": "文本转 Slug",
    "category": "社区插件",
    "description": "将输入文本转换为 URL 友好的短横线标识"
  },
  "config": {
    "type": "object",
    "required": ["text"],
    "properties": {
      "text": { "type": "string", "title": "源文本" },
      "lowercase": { "type": "boolean", "title": "转为小写", "default": true },
      "outputVariable": { "type": "string", "title": "保存到变量" }
    }
  },
  "ui": {
    "icon": "Code2",
    "tone": "blue",
    "group": "common",
    "fields": ["text", "lowercase", "outputVariable"]
  }
}
```

### Using Workspace Connections (`connectionId`)
If `config.properties` includes `"connectionId"`, Jiexing automatically resolves that connection from **连接管理**, decrypts all DPAPI `secretRefs`, and injects the plaintext fields into `payload["connection"]` passed to `run.py`.

## 3. `run.py` Stdin / Stdout Contract

Jiexing runs `run.py` with `PYTHONIOENCODING=utf-8` and `PYTHONUTF8=1`, passing one JSON object on `stdin` and reading one JSON object from `stdout`:

```python
import json
import re
import sys


def main() -> None:
    payload = json.loads(sys.stdin.read() or "{}")
    config = payload.get("config") or {}
    # connection = payload.get("connection") or {}  # populated if config.connectionId is set

    text = str(config.get("text", "")).strip()
    if not text:
        print(json.dumps({"ok": False, "error": "源文本不能为空"}, ensure_ascii=False))
        return

    slug = re.sub(r"[^a-zA-Z0-9]+", "-", text).strip("-")
    if config.get("lowercase", True):
        slug = slug.lower()

    print(json.dumps({
        "ok": True,
        "value": slug,
        "outputs": {"slug": slug},
    }, ensure_ascii=False))


if __name__ == "__main__":
    main()
```

### Rules for Reliable Plugins
- Always return valid JSON on `stdout` (`{"ok": true, "value": ..., "outputs": {...}}` or `{"ok": false, "error": "..."}`).
- Never write debug logs to `stdout` (write diagnostics to `sys.stderr`).
- Prefer Python standard library (`urllib.request`, `json`, `re`, `hmac`, `hashlib`, `base64`, `sqlite3`) so plugins run out of the box with zero `pip install`.

## 4. Publishing to `fy-xiaofeng/jiexing-plugins`

Add an entry to `registry.json` in `fy-xiaofeng/jiexing-plugins`:

```json
{
  "id": "example-slugify",
  "actionId": "plugin.example.slugify",
  "name": "文本转 Slug",
  "category": "社区插件",
  "runtime": "python",
  "author": "YourName",
  "version": "1.0.0",
  "description": "将输入文本转换为 URL 友好的短横线标识",
  "path": "plugins/example-slugify",
  "files": ["plugin.json", "run.py"]
}
```

Once merged, every Jiexing user can install it with one click in **扩展中心 → GitHub 社区仓库** and use it immediately without restarting.
