# 上游同步记录

检查日期为 2026-12-16，插件版本为 `0.4.0`。

## 专用技能

- 八个专用技能沿用 [yuque/yuque-ecosystem 的同步基准 `2959228`](https://github.com/yuque/yuque-ecosystem/tree/2959228ad3e8acf7503a56ace8e33a9f54afd0e1/skills)，保留本仓库已调整的调用示例。
- `skills/yuque/` 由本插件维护，作为八个专用技能的统一入口。

## MCP 正式版

- 两份 MCP 配置均固定使用 `npx -y yuque-mcp@1.3.1`。[npm 包](https://www.npmjs.com/package/yuque-mcp/v/1.3.1)于 2026-12-16 发布，`gitHead` 为 `f1e439a2d2d8c9def8df2e74824a117102fe9d3f`，与[官方 v1.3.1 发布](https://github.com/yuque/yuque-mcp-server/releases/tag/v1.3.1)一致。
- Codex 配置转发 `YUQUE_TOKEN` 和可选的 `YUQUE_HOST`。站点根地址会规范化为 `/api/v2`，也可直接配置完整 API 地址。[1.3.1 配置说明](https://github.com/yuque/yuque-mcp-server/blob/v1.3.1/docs/clients.md)
- `yuque_search` 的 `page` 从 `1` 开始，返回 `{ total, items }`。当语雀 API 返回 `data` 数组时，MCP 会保留 `meta.total` 并映射文档和知识库的匹配项，避免误报零条。[上游修复 #103](https://github.com/yuque/yuque-mcp-server/pull/103)
- `yuque_list_books` 省略 `login` 时列出当前用户的知识库。知识库和文档列表都使用 `offset` 和 `limit`。Markdown 正文与文档元数据分开更新。[1.3.1 工具契约](https://github.com/yuque/yuque-mcp-server/blob/v1.3.1/docs/capability-scope.md)
- 自 [v1.3.0](https://github.com/yuque/yuque-mcp-server/releases/tag/v1.3.0) 起，创建 Markdown 文档时默认使用 YMD 引擎。新增 `yuque_get_doc_outline`、`yuque_get_doc_section` 和 `yuque_update_doc_section`。更新章节时，将读取结果中的 `content_hash` 作为 `expected_content_hash` 传入。
