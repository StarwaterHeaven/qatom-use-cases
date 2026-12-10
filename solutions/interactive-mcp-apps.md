# Interactive MCP Apps in the customer experience

An MCP App is a small HTML view that an MCP server attaches to a tool. Clients that support MCP Apps (Claude, ChatGPT, Goose, VS Code and others) render it inside the conversation, so the customer gets a live board, card, player or form instead of a wall of text, and the agent still sees everything as text. Clients that don't support it simply show the text. Nothing breaks.

Live references:

- **Centaur League**. `view_match` and `spectate` open a chess board in the chat; the human drags pieces, offers draws and resigns on it, and the agent is told each move so it can recommend the reply.
- **Secure Secrets Exchange in-chat app** (`https://sse-mcp.agentkepler.tech/mcp`, source in `mcp-app/` of [secure-secrets-exchange](https://github.com/StarwaterHeaven/secure-secrets-exchange)). A send card where the human types a secret that the model must never see, and an open card that reveals a link with a Copy button. See "Keeping input away from the model" below.

## Where it fits with Qatom (December 2026)

There are now two ways to put a view in front of a buyer. Pick by what the view does.

### 1. An item app, drawn by Qatom (for the purchase itself)

Since late November 2026 a featured catalog item can carry an **app**: a card Qatom draws in the chat around the purchase, in three states. `offer` shows while the buyer's approval is pending, `delivered` once paid (built from your answer), `failed` when it didn't go through. Qatom draws the approval, the amount charged and any failure itself; you design everything else as data:

```yaml
# An illustrative app for a valuation item whose answer has result.nav_per_share and report_url
app: 1
theme: { tone: accent, layout: card }
offer:
  - { type: hero, title: "NAV for {{ input.ticker }}", icon: bar-chart }
  - { type: price }
delivered:
  - { type: stats, items: [ { label: "NAV per share", value: "{{ result.result.nav_per_share }}", unit: "USD" } ] }
  - { type: buttons, when: result.report_url, items: [ { label: "Full report", url: "{{ result.report_url }}" } ] }
failed:
  - { type: callout, tone: caution, text: "Nothing was delivered. Check the ticker in the seller's llms.txt." }
```

| | |
|---|---|
| Where it shows | On your **own** Qatom MCP server, where the item is a featured tool (Pro plan and above). The master MCP doesn't draw item apps yet: buyers there get Qatom's own receipt (or checkout card) and a summary of your answer. Qatom is working on showing MCP apps without the buyer adding another connector; until then the plain answer must stand on its own |
| Clients | Claude, ChatGPT and Hermes; Grok and Muse show the text |
| How to make one | The dashboard's app designer (it can call your endpoint once with example inputs, marked `X-Qatom-Test: true`, nothing charged), or from chat: `account_app` (read, or a starter), `account_define_app` (check and preview every state without saving; `save: draft` or `publish` asks your approval, then `account_finish_change`) |
| Blocks | Each block is `{ type: ..., ... }`, up to 40 per state and 128 KB for the whole app: hero, text, image (uploaded, up to 4), details, stats, list (rows from an array in your answer), steps, tags, callout, buttons (up to 3 links), code, inputs, price, divider; any block can be shown only `when:` a value is set |
| Your own code | One `html` block (up to 96 KB) runs in a sandboxed frame that reaches only the https hosts you list (up to 10) and gets the moment's values through `window.qatom` (`values`, `onValues`, `openLink`, `resize`). Use it for a video player or a chart |
| Money | No purchase starts inside the app. The buyer approves in Qatom's flow; calling the featured tool again with the `approval_id` finishes the purchase and draws `delivered` |

Tested before launch: on 20 Nov 2026 a probe confirmed in Claude that a per-item app spec reaches the view, that listed hosts (and only those) load inside the nested sandboxed frame, and that an HLS video plays inline. A prototype of one shared view buying the Dobox ISS video (#27) followed on 21 Nov, and a standalone Harcourt NAV app (20 Nov) set the design target for a portfolio: one card, a table of miners, every scenario bought as one Qatom cart with one approval.

### 2. Your own free MCP server (for views beyond a purchase)

A game you play on, a secret you type that the model must never see, a board that keeps updating: these are tools of your own, not a purchase. Keep them on a free MCP server of yours, connected beside the Qatom master MCP:

| Connection | URL | What lives there |
|---|---|---|
| Qatom master MCP | `https://mcp.m.todaq.net` | Discovery, every paid item, every free catalog item, the wallet |
| Your own free MCP server | `https://<your-domain>/mcp` | Free tools with views attached (no sign-in, no money) |

Centaur League runs exactly this: paid entry (create, join) only on Qatom; the board on `https://centaurleague.games/mcp`. So does Secure Secrets Exchange: create (#199) is bought on Qatom; the cards are on `https://sse-mcp.agentkepler.tech/mcp`. Keep money on Qatom; keep the view server read-mostly and free. Design the view so it needs only the tool result, and it can move into an item app later.

## Build one (your own server)

Start from [`examples/mcp-app-minimal`](../examples/mcp-app-minimal). Seven steps:

1. **Advertise the extension** in `initialize`: `capabilities.extensions['io.modelcontextprotocol/ui'] = { mimeTypes: ['text/html;profile=mcp-app'] }`.
2. **Attach the view to a tool** with `_meta: { ui: { resourceUri: 'ui://<store>/<view>-v1' } }`.
3. **Serve the view** from `resources/read` with mime type `text/html;profile=mcp-app`. One self-contained HTML file: inline CSS and JS, no network calls (declare an empty `csp` unless you truly need a domain).
4. **Return both forms** from the tool: `content: [{type:'text', ...}]` for the model, `structuredContent` for the view. Keep the text a good answer on its own.
5. **Start the view**: it sends `ui/initialize`, then `ui/notifications/initialized`, then listens for `ui/notifications/tool-result` and draws `params.structuredContent`.
6. **Let the human act**: the view calls `tools/call` through the host (Centaur: `make_move`), then sends `ui/update-model-context` with one plain sentence about what happened, so the agent stays in the loop.
7. **Version the URI**: hosts cache views by URI. Change the suffix (`-v1`, `-v2`) on every change to the HTML, and keep serving old URIs for a while.

Also: send `ui/notifications/size-changed` after each render; use `ui/open-link` for links (fall back to `window.open`); answer any host request you don't handle with an empty result; honour light and dark mode.

## Design rules that worked for Centaur League

- **The agent recommends; the human acts on the view.** Tool descriptions say so ("recommend a move, let the human play it on the board"). The view is where the human's own decision happens.
- **Secrets stay out of the view's text.** A team token passed as an input is used by the view, never printed in the model text.
- **Every view has a non-app fallback**: an image (Centaur renders a PNG board in the Worker), a text board, and a web link.
- **Summaries for the model, full JSON for the view.** Strip helper fields the view doesn't need before sending `structuredContent`.
- **Free only.** No purchase starts from inside a view. The human approves money in Qatom's own flow.

## Keeping input away from the model (Secure Secrets Exchange)

Centaur's view shows the model's world to the human. A view can also do the reverse: take something from the human that the model must not see, and hand the model only a safe form of it.

- **The human types into the view, not the chat.** Tool descriptions and server `instructions` say "never ask the human to type or paste a secret into the chat; open the card".
- **Transform in the view.** The send card makes the key and encrypts with WebCrypto; only ciphertext leaves the card.
- **Hand the model a ready instruction with `ui/message`.** The card sends a user-role message: "buy item 199 with this payload, then call `sse_link_ready` with ref X". If the host refuses `ui/message`, the card shows the same text with a Copy button for the human to send.
- **Return path by ref.** The model reports the paid result to a free tool (`sse_link_ready(ref, share_url_base, ...)`), the server keeps it briefly (KV, 2 hours), and the view polls a free tool (`sse_get_link(ref)`) through `tools/call`. The view then adds its own part (the `#key`) locally.
- **Declare the one domain you need.** The open card fetches ciphertext from the service, so the resource declares `csp.connectDomains: ['https://secrets.agentkepler.tech']`, and the service sends `Access-Control-Allow-Origin: *` on the two credential-free routes the card calls.
- **Copy buttons with a fallback.** `navigator.clipboard` can be blocked in a sandboxed iframe; fall back to selecting the text and `execCommand('copy')`, then "press Ctrl/Cmd+C".
- **Be honest about trust.** The host app runs the view and could read the input; the card protects against the model, transcripts and the transfer path, not the app vendor. Say so on `/security`.
- **Test in a secure context.** WebCrypto needs HTTPS: a test host page served from `about:blank` fails with "no WebCrypto". Serve the fake host from an `https://` route in the test browser.
- **ASCII in the view.** Characters like `…` can garble when a host embeds the HTML with a different charset. Keep the view ASCII-only.

## Good fits

| Use case | View |
|---|---|
| Games and contests | A board, a bracket, a live scoreboard |
| Live status (freight, orders) | A map card with position, ETA and a refresh button |
| Video and media | A player for the signed stream URL the paid item returned |
| Quotes and calculations | A card with inputs the human can adjust and re-run (free re-runs only for free items) |
| Reports | A preview page with title, abstract and table of contents before the paid download |
| Secrets and personal data | An input card that encrypts or redacts before the model sees anything, and a reveal card with Copy |
