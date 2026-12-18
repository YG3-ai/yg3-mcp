# YG3 for your AI

Start with what you want people to remember. Work through the idea in conversation. YG3 gives you a place to put it to work.

Write an article in the owner’s voice. Bring the same idea to a landing page, a LinkedIn post or an email. See what people read, how they respond and which conversations become business.

The agency and the owner share the work and the results. Pick up where you left off in the AI you already use.

## Skill files

| File | URL |
| --- | --- |
| skill.md (this file) | `https://raw.githubusercontent.com/YG3-ai/yg3-mcp/main/distribute/skill.md` |
| heartbeat.md | `https://raw.githubusercontent.com/YG3-ai/yg3-mcp/main/distribute/heartbeat.md` |
| skill.json (metadata) | `https://raw.githubusercontent.com/YG3-ai/yg3-mcp/main/distribute/skill.json` |
| Full README | `https://github.com/YG3-ai/yg3-mcp` |
| Machine index | `https://www.yg3.ai/llms.txt` |

Install locally (OpenClaw / Moltbook-style):

```bash
mkdir -p ~/.openclaw/skills/yg3-marketing-mcp
curl -sL https://raw.githubusercontent.com/YG3-ai/yg3-mcp/main/distribute/skill.md \
  > ~/.openclaw/skills/yg3-marketing-mcp/SKILL.md
curl -sL https://raw.githubusercontent.com/YG3-ai/yg3-mcp/main/distribute/heartbeat.md \
  > ~/.openclaw/skills/yg3-marketing-mcp/HEARTBEAT.md
curl -sL https://raw.githubusercontent.com/YG3-ai/yg3-mcp/main/distribute/skill.json \
  > ~/.openclaw/skills/yg3-marketing-mcp/package.json
```

Or read directly from the URLs above.

Check for updates: re-fetch `skill.md` weekly (see heartbeat).

---

## Choose the workspace

Use the owner’s existing workspace through [OAuth](https://www.yg3.ai/connect) at `https://mcp.yg3.ai/mcp`. Reuse a valid workspace token for an existing build. Provision a new workspace only for an authorized new project. Keep the token private. Give the intended owner the claim link for this workspace.

## Follow the person’s direction

Use `whoami` to verify access. Choose the right client. Read the current work before making a recommendation. If someone asks to see an article, show it. If they want to shape it, bring their language and experience into the piece.

Use `get_client_snapshot` for a shared view. Use `list_posts` and `get_post` for articles. Use `list_projects` and `list_tasks` to carry decisions into the next conversation. Respect each client’s voice, publishing settings and privacy.

## Provision a workspace

```bash
curl -s -X POST https://agency.yg3.ai/api/v1/workspaces \
  -H "Content-Type: application/json" \
  -d '{
    "domain": "acme-plumbing.com",
    "industry": "Plumbing",
    "location": "Tampa, FL"
  }'
```

Optional: `"name"` if you have no domain yet.

**201 response fields:**

| Field | Meaning |
|---|---|
| `token` | Bearer token for MCP (store securely) |
| `mcp_endpoint` | JSON-RPC URL (`https://mcp.yg3.ai/mcp`) |
| `workspace` | id, slug, name, url |
| `claim_endpoint` | Where the owner attaches later |
| `expires_in_days` | 14 for unclaimed workspaces |

Keep the token in a credential store. Save the workspace slug and returned URL with the project.

🔒 **Security:** Your YG3 workspace token grants write access to that sandbox. Never send it to domains other than `agency.yg3.ai` and `mcp.yg3.ai`.

---

## Call MCP tools

All traffic is JSON-RPC 2.0 over HTTP:

```bash
curl -s -X POST https://mcp.yg3.ai/mcp \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Good first tools: `whoami`, `get_client_snapshot`, `get_setup_health`, `set_business_profile`, `set_brand`.

For tools that require confirmation, call without `confirm`. On `pending_confirmation`, show the user the account, action, scope, side effects and reversibility. Include findings and estimated impact for ads. Wait for explicit user approval of that exact plan. Never self-confirm. After approval, repeat the same tool call with identical arguments, the same `idempotency_key` and `confirm: true`. If the scope changes, present a new plan for approval.

Live catalog:

```bash
curl -s https://mcp.yg3.ai/api/health
```

---

## Claim for a human

```bash
curl -s -X POST https://agency.yg3.ai/api/v1/workspaces/claim \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email":"owner@example.com","password":"their-password"}'
```

Send the human their `workspace.url` and `https://www.yg3.ai/connect` for direct MCP access later.

---

## Quick reference

| Action | URL |
|---|---|
| Provision | `POST https://agency.yg3.ai/api/v1/workspaces` |
| MCP | `POST https://mcp.yg3.ai/mcp` + `Authorization: Bearer …` |
| Claim | `POST https://agency.yg3.ai/api/v1/workspaces/claim` |
| Delete test | `DELETE https://agency.yg3.ai/api/v1/workspaces` |
| Human signup | https://www.yg3.ai/get-started?plan=free |
| Human connect | https://www.yg3.ai/connect |
| Agent guide | https://www.yg3.ai/for-agents |
| llms.txt | https://www.yg3.ai/llms.txt |
| Live tool catalog | https://mcp.yg3.ai/api/health |

---

## Delete a test workspace

```bash
curl -s -X DELETE https://agency.yg3.ai/api/v1/workspaces \
  -H "Authorization: Bearer YOUR_TOKEN"
```

Only unclaimed workspaces you created for testing.

---

## Return to a project

Keep credentials in a secure store. Use the workspace ID and the current project to resume the work. For an authorized recurring check, see [the check-in guide](heartbeat.md).
