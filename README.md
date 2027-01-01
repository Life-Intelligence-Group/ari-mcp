<p align="center">
  <img src="assets/ari-icon-512.png" alt="Ari AI Chief of Staff" width="112" height="112" />
</p>

<h1 align="center">Ari AI Chief of Staff — Remote MCP Server</h1>

<p align="center">
  Connect <strong>Claude</strong>, <strong>ChatGPT</strong>, <strong>Microsoft 365 Copilot</strong>, <strong>Grok</strong>, <strong>Cursor</strong>, <strong>VS Code</strong>, <strong>DeepSeek</strong>, and any MCP-compatible AI client to <strong>Ari</strong>, your AI Chief of Staff by <a href="https://askariapp.com">Life Intelligence Group</a>.
</p>

<p align="center">
  <a href="https://askariapp.com/mcp">Setup Guide</a> &middot;
  <a href="https://askariapp.com">Get Started</a> &middot;
  <a href="https://youtu.be/dYJmiYIFIK4">Video Walkthrough</a> &middot;
  <a href="https://taskspur.com/privacy-policy">Privacy Policy</a> &middot;
  <a href="https://taskspur.com/terms-and-conditions">Terms of Use</a>
</p>

---

## Remote MCP Endpoint

- **Server URL:** `https://ari.lifeintelligencegroup.com/mcp`
- **Transport:** Streamable HTTP (`streamable-http`)
- **Authentication:** OAuth 2.1 with PKCE (`S256`) and Dynamic Client Registration (RFC 7591)
- **Official MCP Registry ID:** `com.lifeintelligencegroup/ari-chief-of-staff`

> **Account Requirement:** To use this MCP server, you need an active Ari account from Life Intelligence Group (free tier/trial available at [askariapp.com](https://askariapp.com)).

---

## What Ari Can Do

Within your OAuth-authorized scopes and preview-before-write approval flow, Ari gives your AI client structured access to:

- **Goals & Tasks:** List, create, update, schedule, prioritize, and track personal and company goals, delivery milestones, and daily plans.
- **Notes & Company Knowledge:** Search and manage personal notes and uploaded company documents strictly within the companies you authorize during sign-in.
- **CRM & Pipelines:** Search leads and deals, inspect follow-ups due, log notes/touches, and update deal stages.
- **Team Collaboration:** Read team briefs, review team chats, send messages/action cards, and manage goal membership where authorized.
- **Finance Tracking:** Review finance summaries/reports and prepare or execute preview-gated finance bill actions.
- **Advisory Consultations:** Run optional Executive AI Team and Life Coach consultations.

> **Important Disclaimers:** Ari workspace summaries, finance reports, executive consultations, and life coaching are for informational and productivity support only. **Not financial advice. Not medical advice.**

---

## Quick Setup

### Claude (Web & Desktop)
1. Open **Claude → Settings → Connectors → Add custom connector**.
2. Name it **Ari AI Chief of Staff** and enter `https://ari.lifeintelligencegroup.com/mcp`.
3. Click **Connect**, sign in to your Ari account, choose your company scope, and approve.

### ChatGPT
1. Open **ChatGPT → Settings → Apps / Connectors → Create connector** (Developer Mode) or install from ChatGPT Apps once published.
2. Enter `https://ari.lifeintelligencegroup.com/mcp` with OAuth authentication and complete sign-in.

### Cursor / VS Code / Windsurf / Cherry Studio (DeepSeek & Qwen)
Add the remote server to your `mcp.json` configuration:

```json
{
  "mcpServers": {
    "ari-chief-of-staff": {
      "url": "https://ari.lifeintelligencegroup.com/mcp"
    }
  }
}
```

### Grok
Open `grok.com/connectors` → **New Connector → Custom**, enter `https://ari.lifeintelligencegroup.com/mcp`, and complete OAuth sign-in.

For full step-by-step setup guides across every client, visit **[askariapp.com/mcp](https://askariapp.com/mcp)**.

---

## Example Prompts

- *"Show my active goals and top priority tasks for today's daily plan in Ari."*
- *"Search my notes and approved company documents for Q1 launch priorities."*
- *"Check my CRM follow-ups due this week and draft a summary."*
- *"Read my latest team brief and highlight any blockers."*

---

## Support & Links

- **Product & Sign-Up:** https://askariapp.com
- **MCP Setup Guide & Support:** https://askariapp.com/mcp
- **Video Walkthrough:** https://youtu.be/dYJmiYIFIK4
- **Security Policy:** [SECURITY.md](SECURITY.md)
- **Privacy Policy:** https://taskspur.com/privacy-policy
- **Terms of Use:** https://taskspur.com/terms-and-conditions
