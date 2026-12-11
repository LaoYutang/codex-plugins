# 上游同步记录

检查日期为 2026-12-11，插件版本为 `0.3.0`。

## 专用技能

- 八个专用技能沿用 [yuque/yuque-ecosystem 的同步基准 `2959228`](https://github.com/yuque/yuque-ecosystem/tree/2959228ad3e8acf7503a56ace8e33a9f54afd0e1/skills)。本次按 MCP 1.2.0 接口调整调用示例，保留各自的工作流。
- `skills/yuque/` 由本插件维护，作为八个专用技能的统一入口。

## MCP 正式版

- 两份 MCP 配置均固定使用 `npx -y yuque-mcp@1.2.0`。npm 包于 2026-12-07 发布，`gitHead` 为 `66a9f2bea120ea86e35ff1452fe02d6bc6d25193`。[官方 1.2.0 发布](https://github.com/yuque/yuque-mcp-server/releases/tag/v1.2.0)
- Codex 配置转发 `YUQUE_TOKEN` 和可选的 `YUQUE_HOST`。站点根地址会规范化为 `/api/v2`，也可直接配置完整 API 地址。[1.2.0 配置说明](https://github.com/yuque/yuque-mcp-server/blob/v1.2.0/docs/clients.md)
- `yuque_search` 支持从 `1` 开始的 `page`，返回 `{ total, items }`。`yuque_list_books` 省略 `login` 时列出当前用户的知识库。知识库和文档列表都使用 `offset` 和 `limit`。Markdown 正文与文档元数据分开更新。[1.2.0 工具契约](https://github.com/yuque/yuque-mcp-server/blob/v1.2.0/docs/capability-scope.md)
