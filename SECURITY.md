# Security & Privacy — Ari AI Chief of Staff MCP

## Authentication & Authorization
- **Remote MCP Endpoint:** `https://ari.lifeintelligencegroup.com/mcp` (Streamable HTTP over HTTPS / TLS 1.2+)
- **OAuth 2.1 + PKCE (`S256`):** Supports Dynamic Client Registration (RFC 7591) and standard OAuth 2.1 authorization code + refresh token flows.
- **Scoped Access:** Permissions are granted per user and per authorized company workspace on the Ask Ari consent screen.
- **Preview-Gated Writes:** Mutating actions require explicit user confirmation before execution.
- **Token Revocation:** Users can disconnect or revoke any AI client at any time from **Ask Ari → Settings → Connect Your AI** or via `/mcp/revoke`.

## Privacy & Data Handling
- Customer workspace data is **not** sold or used to train third-party foundation models.
- Privacy Policy: https://taskspur.com/privacy-policy
- Terms of Use: https://taskspur.com/terms-and-conditions
- Setup & Support: https://askariapp.com/mcp

## Reporting a Security Issue
Please contact Life Intelligence Group via https://askariapp.com/mcp. Do not open public GitHub issues for security vulnerabilities.
