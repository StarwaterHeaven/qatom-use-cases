# Start here: the setup every use case shares

Do these once. Every recipe in this repo assumes them.

## As a buyer (or to test your own items)

1. **Connect the Qatom master MCP.** In Claude: Settings > Connectors > Add custom connector, URL `https://mcp.m.todaq.net` (connectors saved with `/mcp` keep working), sign in. Grok: grok.com/connectors > Custom, same URL. Any other MCP client: add it as a remote MCP server. Sign-in is OAuth in your client's own connector flow.
2. **Check the agent's wallet.** Ask: *"Check my Qatom agent wallet."* (`agent_wallet_info`). Signing in gives you a primary twin (your wallet, MFA-gated) and an agent twin (the agent's wallet).
3. **Fund it a little.** `fund_primary_wallet` gives you a card top-up page; `transfer_to_agent` moves an amount from your primary to the agent twin. The agent can never spend more than its twin holds, and never touches your primary wallet or your card.
4. **Find and buy.** *"Search the Qatom catalog for weather."* (`catalog_search`), then *"Buy item 80 for Lima."* (`agent_checkout`, which pays from the agent twin; `guest_checkout` is only for sending a person a payment link, and `guest_checkout_result` then tells the agent, from Qatom, when they paid and what was delivered). Your agent asks you before paying, unless the price is within the auto-approve limit you set. Free items cost 0.000. Several items at once go in a cart (`cart_add_item`, then `cart_pay` with one approval, or `cart_checkout` for one card link).

## As a seller

1. **Open the Dashboard** at https://dashboard.qatom.ai and set your **business name** first (Account); it is the seller name buyers see. Plans are metered in Credits (each sale of your items uses 1): Builder (free, 5,000 a month), Weekend Builder ($5), Pro ($20), Max ($300), Scale ($2,500), Enterprise. Your own MCP server, which private items, featured tools and item apps need, comes with Pro and above. Settings → Billing has the current terms.
2. **Install the seller guide** in your agent and let it walk you through first use case, endpoint, schema, listing, `llms.txt` and the launch report:
   ```bash
   npx skills add StarwaterHeaven/qatom-seller-guide --skill qatom-seller-guide
   ```
3. **Host the endpoint.** The fastest path is the Worker template: https://github.com/StarwaterHeaven/qatom-hack-the-andes/tree/main/template . It reads one `catalog.json`, validates inputs, guards the paid route (secret path plus Qatom's `Authorization` fulfilment header), serves `/llms.txt` and runs the free feedback item.
4. **Create items** (Catalog items > New item): name, price (0 for free; paid items at least 0.001 USD-TDN), method, endpoint, description (up to 1,024 characters, pointing to your `llms.txt`), input schema with `additionalProperties: false`.
5. **Guard every paid item**: under *Request headers & secret parameters* add a Sensitive header `Authorization: Bearer <token>` and click *Save headers & parameters*. Your endpoint checks it.
6. **Create it public if that's what it should be, then test it straight away.** Visibility can't be changed after creation, so pick the final one: public for anything sold through the catalog, private only for items that stay on your own MCP instance. Buy it once yourself with `agent_checkout` before you announce it. After saving a header on the item page, reload and check it is listed.
7. **Add the defaults**: a free customer-feedback item and a free check beside every paid item.

## After launch

Payments land on each item's twin. Seeing them, verifying them, moving funds to the twin you pay out from, and setting auto-distributions happen in the Qatom Console. See the Console skill: https://github.com/StarwaterHeaven/qatom-console-skill .

## Words you'll meet

| Word | Meaning |
|---|---|
| Twin | A wallet-and-identity micro-app. You have a primary twin and an agent twin; each catalog item has its own provider twin |
| USD-TDN | USD-denominated settlement token; settles to 0.001 |
| Catalog item | One thing for sale at one price, with one endpoint and one input schema |
| Master MCP | `https://mcp.m.todaq.net`: discovery of every public item, plus the wallet, cart and account tools |
| Seller MCP instance | Your own MCP server on Qatom (Pro and above); private items are sold only there, featured items are named tools there, and an item's app is drawn there |
| Credits | How plans are metered; each sale of your items uses your Credits |
| Fulfilment call | Qatom's server-to-server call to your endpoint after a payment settles |
