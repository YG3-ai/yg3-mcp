# Working with YG3

## Choose the workspace

Use the owner’s existing workspace through [OAuth](https://www.yg3.ai/connect) at `https://mcp.yg3.ai/mcp`. Reuse a valid workspace token for an existing build. Provision a new workspace only for an authorized new project. Keep the token private. Give the intended owner the claim link for this workspace.

## Follow the person’s direction

Use `whoami` to verify access. Choose the right client. Read the current work before making a recommendation. If someone asks to see an article, show it. If they want to shape it, bring their language and experience into the piece.

Use `get_client_snapshot` for a shared view. Use `list_posts` and `get_post` for articles. Use `list_projects` and `list_tasks` to carry decisions into the next conversation. Respect each client’s voice, publishing settings and privacy.

## Standard flow

### 1. Provision

```http
POST https://agency.yg3.ai/api/v1/workspaces
Content-Type: application/json

{"domain":"{business-domain.com}","industry":"{industry}","location":"{city, state}"}
```

Store the returned `token` securely. Use `mcp_endpoint` or `https://mcp.yg3.ai/mcp` for all MCP calls.

Always pass `industry` and `location` at provision time — the platform templates SEO metadata and query maps from these fields.

### 2. Orient

Call these MCP tools first:

1. `whoami` — confirm scope
2. `get_client_snapshot` — full workspace state
3. `get_setup_health` — integration status (never infer connection state from memory)
4. `read_platform_doc` with `slug: "getting-started"` if you need operating rules

### 3. Build

Let the request determine the next action. For a website, read the current design and preview a draft. For writing, use the client’s brief and the author’s words. For a result, show the work, dates and measured response together.

Some tools save a draft directly. Check the destination and the user’s intent before acting. For publication, spending or sending, show the exact action and wait for explicit approval.

For tools that require confirmation, call without `confirm`. On `pending_confirmation`, show the user the account, action, scope, side effects and reversibility. Include findings and estimated impact for ads. Wait for explicit user approval of that exact plan. Never self-confirm. After approval, repeat the same tool call with identical arguments, the same `idempotency_key` and `confirm: true`. If the scope changes, present a new plan for approval.

### 4. Hand off

When a human owner exists:

```http
POST https://agency.yg3.ai/api/v1/workspaces/claim
Authorization: Bearer {workspace-token}

{"email":"owner@example.com","password":"{chosen-password}"}
```

Tell the human:

- Their blog URL from `workspace.url`
- That the workspace is on the free plan until they upgrade
- OAuth connect URL if they want to use Claude/ChatGPT directly: `https://www.yg3.ai/connect`

### 5. Clean up tests

```http
DELETE https://agency.yg3.ai/api/v1/workspaces
Authorization: Bearer {workspace-token}
```

Only for unclaimed test workspaces you created and no longer need.

## MCP configuration

### Cursor / VS Code

```json
{
  "mcpServers": {
    "yg3": {
      "url": "https://mcp.yg3.ai/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_WORKSPACE_TOKEN"
      }
    }
  }
}
```

### Raw HTTP

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "get_client_snapshot",
    "arguments": {}
  }
}
```

## Error handling

| Response | Meaning |
|---|---|
| `409 already_connected` | Token is pinned to one workspace — use it, do not provision |
| `401 invalid_token` | Token expired or revoked — provision a new workspace or re-OAuth |
| `429 rate_limited` | Too many anonymous provisions this hour — retry later |
| `upgrade_required` on a write | Free tier boundary — expected, not a bug |
| `pending_confirmation` | Show the plan and wait for explicit user approval before confirming. |

## Health check

A positive tool count shows that the public catalog is available. Compare it with the current identity, permissions and session’s tools/list before diagnosing a connection issue. See https://mcp.yg3.ai/api/health.

## References

- Full README: this repo
- Web guide: https://www.yg3.ai/for-agents
- llms.txt: https://www.yg3.ai/llms.txt
- Example script: `examples/provision-and-call.py`
