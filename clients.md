# 客户端配置与验证

[返回接入指南](README.md) · [授权管理](https://www.othergame.cn/remote-mcp)

服务名建议使用 `othergame`。传输选 Streamable HTTP，地址填 `https://www.othergame.cn/mcp`。网页管理地址以 `/remote-mcp` 结尾，不能填到服务地址栏。

| 客户端 | 建议起点 | 本轮验证范围 |
|---|---|---|
| Codex CLI | 见首页命令，浏览器 OAuth | 已验证工具、资源列表、私有项目写入、截帧、保存重开与撤销 |
| Claude Code | 见首页命令，支持 login 的版本可显式登录 | 已验证 OAuth、连接和撤销，写入待测 |
| Cursor | 在接入页使用安装按钮或下方 JSON | 待端到端验证 |
| [Antigravity](https://antigravity.google/docs/mcp/?tab=ide) | 在 mcpServers 中使用 serverUrl 字段 | 待端到端验证 |
| Trae | 检查当前版本的自定义远程 MCP 服务入口与传输选项 | 待测 |
| Cherry Studio | 检查 MCP 服务器能否选择 Streamable HTTP，填写服务地址 | 待测 |
| Cline / Roo Code | 分别核对扩展版本和 HTTP 传输支持 | 待测，两个扩展的结果不能互推 |
| 豆包电脑版 | 先确认当前账号有自定义远程 MCP 入口，再添加地址并核对授权页 | 待测，聊天回复不能证明安装成功 |

### Cursor 配置

```json
{"mcpServers":{"othergame":{"url":"https://www.othergame.cn/mcp"}}}
```

### Antigravity 配置

```json
{"mcpServers":{"othergame":{"serverUrl":"https://www.othergame.cn/mcp"}}}
```

只合并 othergame 条目，保留原有服务。配置完成后让助手读取连接状态并确认目标项目。看不到远程 HTTP 选项时先检查版本。若客户端支持安全保存请求头但不支持 OAuth，在授权管理页生成短期个人令牌，仅在客户端的私密字段填写 Authorization，取值为 Bearer、一个空格和令牌。不把明文写入项目、共享配置、聊天或截图。

测试完成后在授权管理页核对客户端名称和时间，撤销对应项，再用原会话读取一次状态确认访问已失效。
