# ChatGPT

ChatGPT connects to remote MCP servers with OAuth, so you don't paste a token.

1. In ChatGPT, open **Settings → Apps & Connectors → Create** (developer mode may need to be on for custom connectors; verify against ChatGPT's current docs).
2. **Connector URL:** `https://productoptions.northjstech.com/mcp`
3. **Authentication:** OAuth. ChatGPT discovers the authorization server from `/.well-known/oauth-protected-resource` and registers itself.
4. ChatGPT opens our consent page: sign in to your Shopify admin, check the store, and pick the scopes you allow. Fewer scopes = fewer things ChatGPT can do.
5. Ask: "Use Rich Product Options to list my option sets."

Revoke access any time in **Shopify admin → Apps → Rich Product Options → AI Connector → Connected apps**.

---

**Roman Urdu:** ChatGPT mein Settings → Apps & Connectors → Create kholein, URL `https://productoptions.northjstech.com/mcp` dalein aur OAuth chunein. Shopify admin mein login kar ke scopes approve karein. Access kabhi bhi AI Connector page se revoke kar sakte hain.
