# 界行官方 Agent Skills (`jiexing-skills`)

界行（Jiexing RPA）官方维护的开放 [Agent Skills](https://agentskills.io/) 技能仓库，面向 Claude Code、Cursor、Codex、Antigravity、Gemini CLI 等主流 AI 编程与自动化助手。

## 一键安装

```bash
npx skills add fy-xiaofeng/jiexing-skills
```

或仅安装指定技能：

```bash
npx skills add fy-xiaofeng/jiexing-skills --skill jiexing-rpa
```

## 技能列表

| Skill | 说明 | 文档入口 |
| :--- | :--- | :--- |
| `jiexing-rpa` | 通过本地 MCP / REST API 编排、调试与运行界行桌面/网页自动化流程（含画中画模式、PP-OCRv5 视觉识别），并按规范开发与热加载社区脚本插件 | [skills/jiexing-rpa/SKILL.md](skills/jiexing-rpa/SKILL.md) |

## 使用前提

1. 本地已启动 **界行（Jiexing）** 桌面客户端（本地 API 默认监听 `http://127.0.0.1:18790`）。
2. 如需控制浏览器网页，请在 Chrome / Edge 中安装官方浏览器扩展 [界行·web](https://chromewebstore.google.com/detail/ljfnlclhcdgaelbfdmenmonomhlajgnc)。
3. 社区脚本插件仓库见 [fy-xiaofeng/jiexing-plugins](https://github.com/fy-xiaofeng/jiexing-plugins)。

## 参与贡献

欢迎通过 Issue 或 Pull Request 完善技能说明、补充最佳实践或贡献新的官方场景技能。

## 开源协议

本技能仓库采用 [MIT License](LICENSE) 开源。
