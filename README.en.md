# OtherGame Remote MCP

[中文](README.md) · [Connect and manage access](https://www.othergame.cn/remote-mcp) · [Playable examples](showcase/README.md)

Connect an AI client to a live 2D or 3D game in OtherGame Studio. Keep the browser project open while editing. The remote server can return diagnostics and a rendered frame after a change. No desktop bridge is required.

![Zero Gravity Racing, a community gameplay clip](assets/orbit.gif)

[Play Zero Gravity Racing](https://www.othergame.cn/games/game_f5a64f9857030b310c7fb430f9387d41?play=1). Press Space to start and W to accelerate. The clip shows a previously published community game at an adjusted playback speed.

## Setup

Add `https://www.othergame.cn/mcp` as a Streamable HTTP server. Choose the commands for your client.

**Codex**

```sh
codex mcp add othergame --url https://www.othergame.cn/mcp
```

**Claude Code**

```sh
claude mcp add --transport http othergame https://www.othergame.cn/mcp
claude mcp login othergame
```

**Cursor**

```json
{"mcpServers":{"othergame":{"url":"https://www.othergame.cn/mcp"}}}
```

Check the client name, workspace and permissions in the browser before approving OAuth. Start with read-only access for inspections. To edit, grant write access and open a blank project. Parts of the web interface are in Chinese. Check sign-in availability for your account before starting a session.

## First prompt

> Check your connection and confirm the name of my open blank project. Stop if it already contains work. Build a top-down game where I steer a ship with the arrow keys, dodge pink hazards and collect gold crystals. Give me three shields and a restart action. Check diagnostics, capture the first frame and a gameplay frame, and fix any overlap between the score and the play area. Save and reopen to verify the result. Keep the game private.

Try a rolling ball course, a two-player coin race, a branching mystery or a voice-controlled jump next. [Five prompts in Chinese](README.md#选一条提示词).

## Access and privacy

Use OAuth with PKCE if supported. For clients without OAuth, generate a personal token at the [hub](https://www.othergame.cn/remote-mcp) and store it only in a private credential field. Never post tokens or callbacks. Your AI client may receive project source, diagnostics and screenshots. Review its data settings before sharing sensitive work. Revoke a connection at the hub when you finish.

[Privacy](https://www.othergame.cn/?surface=privacy) · [Terms](https://www.othergame.cn/?surface=terms) · [Pricing](https://www.othergame.cn/pricing)
