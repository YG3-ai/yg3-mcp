# YG3 for your AI

Start with what you want people to remember. Work through the idea in conversation. YG3 gives you a place to put it to work.

Write an article in the owner’s voice. Bring the same idea to a landing page, a LinkedIn post or an email. See what people read, how they respond and which conversations become business.

The agency and the owner share the work and the results. Pick up where you left off in the AI you already use.

| Plan | Price | What you can do |
|---|---|---|
| **Free** | $0 forever | Workspace, site, content, AI search presence; publish on `{slug}.yg3sites.com` |
| **Live** | $20/mo | Same workspace; client domain, canonical URL, badge off |
| **Software** | $500/mo | Manage Google Ads, send outreach and publish on LinkedIn |
| **Managed** | $1,500/mo | Software + YG3 runs channels with partner support |

**Agent setup** https://www.yg3.ai/for-agents<br>
**What you can do** https://www.yg3.ai/answers/marketing-mcp-claude-site-content-outbound<br>
**Pricing** https://www.yg3.ai/pricing · https://www.yg3.ai/pricing.json

**No signup required for agent builds.** One HTTP call provisions a Free sandbox and returns a Bearer token for MCP. Give the owner `claim_endpoint` — **never** `/get-started` (that would mint a second workspace).

| Path | Use when |
|---|---|
| [Human OAuth](#human-path-oauth) | Owner has a YG3 account |
| [Agent provisioning](#agent-path-no-login) | Autonomous agent mid-build, CI, or SDK runtime |

## Quick start (agent path)

```bash
# 1. Provision — no auth
curl -s -X POST https://agency.yg3.ai/api/v1/workspaces \
  -H "Content-Type: application/json" \
  -d '{"domain":"acme.com","industry":"Plumbing","location":"Tampa, FL"}'

# Response includes: token, mcp_endpoint, workspace.url, claim_endpoint

# 2. List MCP tools
curl -s -X POST https://mcp.yg3.ai/mcp \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# 3. Call a tool
curl -s -X POST https://mcp.yg3.ai/mcp \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_client_snapshot","arguments":{}}}'
```

Python example: [`examples/provision-and-call.py`](examples/provision-and-call.py)

## Tools

## Choose the workspace

Use the owner’s existing workspace through [OAuth](https://www.yg3.ai/connect) at `https://mcp.yg3.ai/mcp`. Reuse a valid workspace token for an existing build. Provision a new workspace only for an authorized new project. Keep the token private. Give the intended owner the claim link for this workspace.

## Follow the person’s direction

Use `whoami` to verify access. Choose the right client. Read the current work before making a recommendation. If someone asks to see an article, show it. If they want to shape it, bring their language and experience into the piece.

Use `get_client_snapshot` for a shared view. Use `list_posts` and `get_post` for articles. Use `list_projects` and `list_tasks` to carry decisions into the next conversation. Respect each client’s voice, publishing settings and privacy.

200+ MCP tools (live count: https://mcp.yg3.ai/api/health). Common entry points:

| Tool | Purpose |
|---|---|
| `whoami` | Confirm token scope |
| `get_client_snapshot` | Full workspace state |
| `get_setup_health` | Integration status |
| `set_business_profile` | Business details for the site |
| `set_brand` | Visual identity and brand board |
| `create_post` / `publish_post` | Blog content on Free host |
| `read_platform_doc` | In-MCP docs (`getting-started`, `agent-integration`, `tools-reference`) |

Full catalog after connecting: `tools/list` or `GET https://mcp.yg3.ai/api/health`.

## Human path (OAuth)

**There is no "client vs operator" signup choice.** Humans enter email + password once; the platform resolves their role automatically.

If the human **does not have an account yet** and no agent provisioned a sandbox: **https://www.yg3.ai/get-started?plan=free**

If an agent **already provisioned** a workspace: open **`claim_endpoint`** — do not send them to `/get-started`.

If the human already has a YG3 account (or just claimed):

1. Add **`https://mcp.yg3.ai/mcp`** as a custom MCP connector
2. Sign in when prompted
3. Setup guide (per AI client, including Grok): **https://www.yg3.ai/connect**

Claude Code:

```bash
claude mcp add --transport http yg3 https://mcp.yg3.ai/mcp
```

Cursor / VS Code MCP config: see [`examples/cursor-mcp.json`](examples/cursor-mcp.json)

## Agent path (no login)

### Provision

```
POST https://agency.yg3.ai/api/v1/workspaces
Content-Type: application/json

{
  "domain": "acme-plumbing.com",
  "industry": "Plumbing",
  "location": "Tampa, FL"
}
```

Optional: `"name"` if you have no domain yet.

**201 response:**

| Field | Meaning |
|---|---|
| `workspace` | id, slug, name, url |
| `token` | Bearer token for this workspace |
| `mcp_endpoint` | JSON-RPC URL (also `https://mcp.yg3.ai/mcp`) |
| `claim_endpoint` | Where the owner attaches later |
| `expires_in_days` | 14 for unclaimed workspaces |

**Do not** provision again if you already hold a workspace token for the current job.

### MCP

All calls are JSON-RPC 2.0 over HTTP:

```
POST https://mcp.yg3.ai/mcp
Authorization: Bearer <token>
```

Methods: `tools/list`, `tools/call`, `resources/read`, `initialize`

For tools that require confirmation, call without `confirm`. On `pending_confirmation`, show the user the account, action, scope, side effects and reversibility. Include findings and estimated impact for ads. Wait for explicit user approval of that exact plan. Never self-confirm. After approval, repeat the same tool call with identical arguments, the same `idempotency_key` and `confirm: true`. If the scope changes, present a new plan for approval.

### Claim (human takes over)

```
POST https://agency.yg3.ai/api/v1/workspaces/claim
Authorization: Bearer <workspace-token>

{"email": "owner@example.com", "password": "..."}
```

If the email already has a YG3 account, omit `password` — the workspace attaches to that account.

### Delete a test workspace

```
DELETE https://agency.yg3.ai/api/v1/workspaces
Authorization: Bearer <workspace-token>
```

Only unclaimed workspaces. Archived, not erased.

## Discovery

| Resource | URL |
|---|---|
| Live tool catalog | https://mcp.yg3.ai/api/health |
| Agent guide (web) | https://www.yg3.ai/for-agents |
| Capability answer | https://www.yg3.ai/answers/marketing-mcp-claude-site-content-outbound |
| Human connect page | https://www.yg3.ai/connect |
| Machine-readable index | https://www.yg3.ai/llms.txt |
| MCP OAuth metadata | https://mcp.yg3.ai/.well-known/oauth-protected-resource |

After connecting, read platform docs via MCP:

- `yg3://docs/agent-integration`
- `yg3://docs/getting-started`
- `yg3://docs/tools-reference`

## Sandbox limits

Unclaimed workspaces are Free sandboxes by design:

- **Can:** read everything, set profile/brand/voice, design site, write and publish to `{slug}.yg3sites.com`
- **Cannot:** custom domain (that is Live $20 after claim), email sends, ad spend, LinkedIn posts (Software+)
- **Expires:** 14 days unless claimed

## For agent frameworks

Copy [`AGENTS.md`](AGENTS.md) into your repo or point your agent at this README. It tells coding agents when and how to provision YG3 during a build.

### ClawHub (OpenClaw)

Publishable skill: [`skills/yg3-marketing-mcp/SKILL.md`](skills/yg3-marketing-mcp/SKILL.md)

```bash
clawhub login
clawhub skill publish ./skills/yg3-marketing-mcp --slug yg3-marketing-mcp --name "YG3 Marketing MCP"
```

### Moltbook / curl-based agents

Curlable skill files (Moltbook-style): [`distribute/`](distribute/)

- Install doc: `distribute/skill.md`
- Periodic routine: `distribute/heartbeat.md`
- Metadata: `distribute/skill.json`

Agents can fetch from raw GitHub once this repo is public, or from `https://www.yg3.ai/llms.txt`.

## Registry listings

| File | Purpose |
|---|---|
| [`server.json`](server.json) | Official MCP Registry (`mcp-publisher publish`) |
| [`glama.json`](glama.json) | Glama directory indexing |

Registry namespace: `io.github.YG3-ai/yg3-mcp`

Listed under **Marketing** on [mcpservers.org](https://mcpservers.org/servers/yg3-ai/yg3-mcp) and [Glama](https://glama.ai/mcp/servers/@YG3-ai/yg3-mcp).

## Related

- **Elysia LLM API** (text/vision/image models): https://www.yg3.ai/for-developers
- **Quill** (multi-AI thinking partner, PyPI): https://github.com/YG3-ai/quill

## License

MIT — see [LICENSE](LICENSE).
