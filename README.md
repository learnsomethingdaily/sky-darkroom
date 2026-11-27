# Sky Darkroom MCP server

The real night sky: what to see this month, sky objects and an astrophotography game.

Sky Darkroom (https://skydarkroom.com) is free to use. This is its public, read only [Model Context Protocol](https://modelcontextprotocol.io) server. No account, no API key and no sign-in.

**Server URL:** `https://skydarkroom.com/mcp` (Streamable HTTP)

## Tools

- `search_sky`: Search galaxies, nebulae, star clusters, planets and astrophotography guides
- `sky_this_month`: What's in the night sky this month
- `astrophotography_game`: Free astrophotography game in the browser

Every answer is a short summary with a link to the full page on Sky Darkroom.

## Add it to your AI assistant

- **Claude** (claude.ai, Desktop): Settings, Connectors, Add custom connector, paste `https://skydarkroom.com/mcp`.
- **Claude Code:** `claude mcp add --transport http sky-darkroom https://skydarkroom.com/mcp`
- **ChatGPT:** Settings, Apps and Connectors, Advanced, Developer mode, then Create, paste `https://skydarkroom.com/mcp` (no authentication).
- **Gemini CLI:** `gemini extensions install https://github.com/learnsomethingdaily/sky-darkroom`
- **Cursor:** add to `~/.cursor/mcp.json`:
  ```json
  { "mcpServers": { "sky-darkroom": { "url": "https://skydarkroom.com/mcp" } } }
  ```
- **VS Code (GitHub Copilot):** add to `.vscode/mcp.json`:
  ```json
  { "servers": { "sky-darkroom": { "type": "http", "url": "https://skydarkroom.com/mcp" } } }
  ```
- **Any other MCP client:** use `https://skydarkroom.com/mcp` as a Streamable HTTP server.

Also listed in the official MCP Registry as `com.skydarkroom/sky-darkroom`.

## Privacy

The server is read only and keeps no conversation data. See https://skydarkroom.com/privacy.

## Support

https://skydarkroom.com/contact
