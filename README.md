# OtherGame Remote MCP

[English](README.en.md) · [接入和授权管理](https://www.othergame.cn/remote-mcp) · [客户端配置](clients.md) · [试玩与操作](showcase/README.md)

用你常用的 AI 客户端在浏览器里做游戏。OtherGame（星途异界）的 Remote MCP 能把改动送到已打开的 Studio 项目，再把编译诊断和实机画面传回客户端。无需安装桌面桥接软件。

| [零重力竞速](https://www.othergame.cn/games/game_f5a64f9857030b310c7fb430f9387d41?play=1) | [连杆解密旋转](https://www.othergame.cn/games/game_63fee74ea57a0dd143fa6159e81d48a4?play=1) | [DB12 · 光影与疾速](https://www.othergame.cn/games/game_e757a26839a59e68e70663c188fed210?play=1) |
|---|---|---|
| ![霓虹赛道加速](assets/orbit.gif) | ![翻转连杆接通终点](assets/hinge.gif) | ![车身光影变化](assets/light.gif) |

上图是社区已公开作品的变速实录。点击作品名可直接试玩。它们展示引擎效果，创作过程各不相同。

## 连接 Studio

在支持 Streamable HTTP 的客户端中添加服务 `https://www.othergame.cn/mcp`。也可以把这句话发给支持配置 MCP 的助手。

> 帮我安装 OtherGame MCP：https://www.othergame.cn/mcp

**Codex**

```sh
codex mcp add othergame --url https://www.othergame.cn/mcp
```

**Claude Code**

```sh
claude mcp add --transport http othergame https://www.othergame.cn/mcp
claude mcp login othergame
```

**Cursor** 可在 [AI 连接页](https://www.othergame.cn/remote-mcp) 选择「Antigravity / Cursor」，使用一键安装按钮或复制 JSON。

在浏览器核对客户端、工作区和权限，再完成 OAuth 授权。只看项目时选只读。创作需要项目读写权限。打开一个空白 Studio 项目，保持页面在线，把下面的检查发给 AI。

> 请用 othergame.connection.status 检查连接，列出在线项目。只绑定我指定的空白项目，读取项目名和当前版本，先告诉我绑定结果，暂时不要修改。

## 选一条提示词

| 玩法 | 第一轮要看什么 |
|---|---|
| [霓虹闪避](prompts/1.md) | 键盘移动、碰撞扣盾、重开清零 |
| [3D 滚球](prompts/2.md) | 桥面边界、滚动惯性与掉落重生 |
| [双人抢金币](prompts/3.md) | 两个真实客户端同房，双方比分一致 |
| [深夜第 13 楼](prompts/4.md) | 不同选择能到达不同结局 |
| [声控跳跃](prompts/5.md) | 主动启用麦克风，拒绝后仍可用空格 |

这些是创作起点。先完成一个能操作的场景，再逐步补关卡和表现。要求 AI 在每次写入后检查诊断和截图。比如让它对比小球和桥面的明暗，若边缘看不清就调整背景并重新截帧。最终亲自操作、保存并重开项目。

## 出现问题时

- 连接成功但无法改动时，确认浏览器和客户端使用同一工作区，打开项目并检查写入权限。遇到人工草稿或版本冲突，先保留草稿并重读当前版本。
- 多文件改动过大时按独立功能分批，给每一批使用最新版本。大块素材走 Studio 上传入口。
- 支持的客户端可用 `othergame.source.batch.patch` 和 `captureAfter: true` 请求截帧。即时截图可能早于新画面，等待预览更新后再调用 `othergame.viewport.capture` 核验。
- 可在 [AI 连接页](https://www.othergame.cn/remote-mcp) 撤销授权。不要把令牌、回调地址、私有项目内容或未打码的账号截图贴进公开帖子。

[服务条款](https://www.othergame.cn/?surface=terms) · [隐私政策](https://www.othergame.cn/?surface=privacy) · [定价与分成](https://www.othergame.cn/pricing)
