---
name: yg3-marketing-mcp
description: Shape a story in conversation. Publish through YG3 and see how people respond.
version: 1.0.0
metadata:
  openclaw:
    requires:
      bins:
        - curl
    emoji: "📣"
    homepage: https://www.yg3.ai/for-agents
---

# YG3 for your AI

Start with what you want people to remember. Work through the idea in conversation. YG3 gives you a place to put it to work.

Write an article in the owner’s voice. Bring the same idea to a landing page, a LinkedIn post or an email. See what people read, how they respond and which conversations become business.

The agency and the owner share the work and the results. Pick up where you left off in the AI you already use.

## Choose the workspace

Use the owner’s existing workspace through [OAuth](https://www.yg3.ai/connect) at `https://mcp.yg3.ai/mcp`. Reuse a valid workspace token for an existing build. Provision a new workspace only for an authorized new project. Keep the token private. Give the intended owner the claim link for this workspace.

## Follow the person’s direction

Use `whoami` to verify access. Choose the right client. Read the current work before making a recommendation. If someone asks to see an article, show it. If they want to shape it, bring their language and experience into the piece.

Use `get_client_snapshot` for a shared view. Use `list_posts` and `get_post` for articles. Use `list_projects` and `list_tasks` to carry decisions into the next conversation. Respect each client’s voice, publishing settings and privacy.

## Provision (no auth)

```bash
curl -s -X POST https://agency.yg3.ai/api/v1/workspaces \
  -H "Content-Type: application/json" \
  -d '{"domain":"acme.com","industry":"Plumbing","location":"Tampa, FL"}'
```

Save the returned `token`. Use `mcp_endpoint` or `https://mcp.yg3.ai/mcp` for all MCP calls.

Always include `industry` and `location` at provision time.

**Do not** provision again if you already hold a workspace token for this job.

## First MCP calls

```bash
TOKEN="your_workspace_token"

curl -s -X POST https://mcp.yg3.ai/mcp \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Orient with: `whoami`, `get_client_snapshot`, `get_setup_health`, then `set_business_profile`, `set_brand`, site tools, `create_post` → `publish_post`.

For tools that require confirmation, call without `confirm`. On `pending_confirmation`, show the user the account, action, scope, side effects and reversibility. Include findings and estimated impact for ads. Wait for explicit user approval of that exact plan. Never self-confirm. After approval, repeat the same tool call with identical arguments, the same `idempotency_key` and `confirm: true`. If the scope changes, present a new plan for approval.

## Claim for a human owner

```bash
curl -s -X POST https://agency.yg3.ai/api/v1/workspaces/claim \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email":"owner@example.com","password":"their-password"}'
```

## Clean up test workspaces

```bash
curl -s -X DELETE https://agency.yg3.ai/api/v1/workspaces \
  -H "Authorization: Bearer $TOKEN"
```

Only unclaimed workspaces you no longer need.

## Discovery

| Resource | URL |
|---|---|
| Agent guide | https://www.yg3.ai/for-agents |
| Machine index | https://www.yg3.ai/llms.txt |
| Live tool catalog | https://mcp.yg3.ai/api/health |
| Full README | https://github.com/YG3-ai/yg3-mcp |

## Example

```bash
python3 examples/provision-and-call.py acme.com Plumbing "Tampa, FL"
```

(from this repo after clone)

## Sandbox limits

Unclaimed workspaces: free tier, publish at the returned workspace URL, expire in 14 days. No custom domain, email sends, ad spend, or LinkedIn posts until claimed/upgraded.
