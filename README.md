# Rich Product Options AI Connector: client setup

The connector is an MCP server at **`https://productoptions.northjstech.com/mcp`** (Streamable HTTP). AI clients use it to read, plan and apply option set changes in one Shopify store. Every change is planned first (diff, validation, example prices) and applied only after the merchant agrees.

## Get access

- **Sign in (recommended):** give the client only the address above. It opens your browser, you enter your store, Shopify admin confirms it's you, and you choose what the app may do. Nothing to copy or store.
- **Personal access token (fallback):** for servers and tools without a browser. Create one in **Shopify admin → Apps → Rich Product Options → AI Connector → Manual**, and keep it in an environment variable (`RPO_TOKEN`), never in a committed file.

## Claude plugin

Install the [Rich Product Options](https://apps.shopify.com/rich-product-options) app on your store first.

**Claude (web, desktop):** open **Customize → Plugins → Add → Add marketplace**, enter `northJsTech/rich-product-options-plugin`, install the plugin and press **Connect**.

**Claude Code:**

```bash
claude plugin marketplace add northJsTech/rich-product-options-plugin
claude plugin install rich-product-options@north-js-tech
claude mcp login plugin:rich-product-options:rich-product-options
```

Your browser opens Shopify, where you choose what the AI app may do. **Build complete sets** also allows prices, calculator, personalizer, design and images. You can change it later under **AI Connector → Connected apps → Change permissions**.

## Other clients

- **claude.ai / Claude Desktop without the plugin:** Customize → Connectors → Add custom connector → the address.
- **ChatGPT:** `chatgpt/README.md`.
- **Cursor:** copy `cursor/.cursor/`, then press Connect in its MCP settings.
- **VS Code (Copilot):** copy `vscode-copilot/.vscode/mcp.json`, then start the server and allow the sign-in.
- **Codex CLI:** merge `codex/config.toml`, then `codex mcp login rich-product-options`.
- **Gemini CLI:** merge `gemini/settings.json`, then `/mcp auth rich-product-options`.
- **Windsurf and other clients:** `windsurf/mcp_config.json` or `generic/mcp.json` (token).

Client formats change often; only the Claude Code steps were checked against its current docs (2026-12-25).

## First prompt

> Use Rich Product Options: call rpo_get_started, then list my active option sets.

## Safety

- Tokens are shown once and stored only as hashes; revoke them any time on the AI Connector page.
- Option sets can't be deleted through the connector; changes to live sets, publishing, bulk prices, formulas and V2 upgrades are applied only when you press Save in the app. The AI cannot do it for you.
- Buyer uploads, personalization text and customer data are never returned.
- The AI Connector page has a kill switch that turns the connector off for your store.

---

## Roman Urdu

Connector ek MCP server hai: **`https://productoptions.northjstech.com/mcp`**. AI client is se aap ke store ke option sets parh sakta hai aur tabdeeliyan _plan_ kar sakta hai; har tabdeeli pehle diff, validation aur example price ke saath dikhai jati hai, aur sirf aap ki ijazat ke baad lagti hai.

- **claude.ai / ChatGPT:** URL ko connector ke taur par add karein, Shopify admin mein login kar ke scopes approve karein (OAuth).
- **Claude Code, Cursor, VS Code, Gemini, Codex:** sirf address add karein aur browser mein sign in karein; token ki zaroorat nahi.
- Token sirf un tools ke liye hai jo browser nahi khol sakte (AI Connector page → Manual). AI Connector page se kabhi bhi access revoke kar sakte hain; wahan kill switch bhi hai.
- Sets connector se delete nahi hote. Live sets, publish, bulk price, price formula aur V2 upgrade sirf tab lagte hain jab aap app mein **Save** dabayein; AI khud nahi kar sakta.
- Buyer ki uploads, personalization text aur customer data kabhi output nahi hota.

Pehla prompt: _"Rich Product Options use karo: rpo_get_started chalao, phir mere active option sets dikhao."_
