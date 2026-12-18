# Connect YG3 to Claude Desktop

Use your existing workspace from Claude Desktop. Leave the token field empty to sign in with OAuth. This extension connects to the same remote tools at https://mcp.yg3.ai/mcp.

## Build

```bash
cd mcpb
npx @anthropic-ai/mcpb pack . ../dist/yg3-marketing-mcp.mcpb
```

Output: **`../dist/yg3-marketing-mcp.mcpb`**

## Upload this file

```
Winning/yg3-mcp/dist/yg3-marketing-mcp.mcpb
```

Or from GitHub after push: download from the repo’s `dist/` folder.

## User config in the bundle

- **Workspace token (optional):** Bearer from `POST https://agency.yg3.ai/api/v1/workspaces`
- **Leave blank:** OAuth via `https://www.yg3.ai/connect`
