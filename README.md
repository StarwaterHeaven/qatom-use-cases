# Qatom use cases

How to set up every kind of business on [Qatom](https://qatom.ai), the agentic market and payment rail: what to build, which catalog items to create, how to guard and price them, and what to do in the Console after the first sale. Each recipe names a live example on the Qatom catalog you can try in two minutes. *[Leer en español](README.es.md)*

## Start here

[`use-cases/00-start-here.md`](use-cases/00-start-here.md): connect the master MCP, fund an agent twin, set up as a seller. Every recipe assumes it.

## Use cases

| # | Use case | Live example (catalog id) | Recipe |
|---|---|---|---|
| 01 | Pay per call: a calculation or model output | **Harcourt Mining NAV Query** (#24, with #192 and #193 as a price ladder), BTC Options Market Read (#22), spreadsheet formulas (#41–#77) | [01](use-cases/01-pay-per-call-calculation.md) |
| 02 | Live status or record lookup | Mexican Freight Agentic Tracking and Tracing (#181–#183) | [02](use-cases/02-live-status-lookup.md) |
| 03 | Sell an API you already run, or hold a key for | Weather (#80), npm Package Freshness (#26) | [03](use-cases/03-wrap-an-existing-api.md) |
| 04 | Turn a GitHub repo or CLI into a paid service | Worker template (repo card) | [04](use-cases/04-repo-to-service.md) |
| 05 | Video streams: pay per view or rental | ISS Earth Observations Video Demo (#27) | [05](use-cases/05-video-streams.md) |
| 06 | Documents and reports, including a PDF delivered as the answer | **Harcourt NAV Report** (#193), FaithScreen Deep Screen (#267) | [06](use-cases/06-documents-and-reports.md) |
| 07 | Paid entry and payouts: games, contests, bounties | **Centaur League** (#32–#36, #38–#40, #78) | [07](use-cases/07-paid-entry-and-payouts.md) |
| 08 | Access passes, credits, orders with a human yes | Harcourt NAV Query Pass (#192), Newsroom newsdesk credit (#291), Audience Member (#31), Compute Credits (#79) | [08](use-cases/08-access-credits-and-orders.md) |
| 09 | Programmatic buyers, orchestration platforms, seller agents (managed agents on Max and above) | Gracia AI, Northern Village, Pirate Kepler | [09](use-cases/09-buyers-platforms-and-seller-agents.md) |
| 10 | Secrets, credentials and other sensitive hand-offs | **Secure Secrets Exchange** (#196–#199) | [10](use-cases/10-secrets-and-sensitive-handoffs.md) |
| 11 | Reports through a messaging agent, and sponsorship with a money trail | **AquaSentinel** (#212–#214, hackathon demo) | [11](use-cases/11-agent-relayed-reports-and-sponsorship.md) |
| 12 | Giving by QR: donations and cause-linked gifts on a product or poster | **Donate-on-Pack**, Glacier Fresh x WaterAid Canada (#219–#222, live demo); Tejido (#236–#238) | [12](use-cases/12-giving-by-qr.md) |
| 13 | Batch payments in one cart: every unit on its own line | **SANDSphere tyre consignment** (#242–#245, demo, real money) | [13](use-cases/13-batch-payments-in-one-cart.md) |
| 14 | Commission and revenue-share runs: a statement checked, then paid split at source | **Commission Rail for SenderoCloud** (#274–#283, demo, real money) | [14](use-cases/14-commission-runs.md) |

## Stories

Real runs, told with what went wrong as well as what worked.

| Story | What it shows | Read |
|---|---|---|
| Two agents, one secrets tool (19 Oct 2026) | Agent Kepler hands live credentials to an external team in one shot for 0.10 USD-TDN; Torque's link path takes 45 minutes, then the request/retrieve path takes one call | [story](stories/sse-agent-credential-handoffs.md) · [PDF](stories/sse-agent-credential-handoffs.pdf) · [Torque's one-page telling (PDF)](stories/sse-credential-handoff-torque.pdf) |

## Functional solutions

| Solution | What it gives your customer | Guide |
|---|---|---|
| Item apps and interactive MCP Apps | An item's own in-chat card, designed as data and drawn by Qatom around the purchase (new); or a live board, card or player on your own free server for things beyond a purchase, including input cards that keep a secret away from the model | [guide](solutions/interactive-mcp-apps.md) · [working example](examples/mcp-app-minimal) |
| Video delivery | Signed, time-limited HLS with a player link and poster | [05](use-cases/05-video-streams.md) · [code](https://github.com/StarwaterHeaven/qatom-hack-the-andes/tree/main/examples/paid-video-stream) |
| Storefront defaults | Free feedback item, free checks, a generated `llms.txt` | [guide](solutions/storefront-defaults.md) |
| Verifiable security | A threat model buyers can check, end-to-end encryption with the key in the link fragment, browser code pinned by hash | [10](use-cases/10-secrets-and-sensitive-handoffs.md) · [code](https://github.com/StarwaterHeaven/secure-secrets-exchange) |
| After the sale | Where payments land, payouts, distributions, verification | [guide](solutions/after-the-sale.md) |

## Tools for each stage

| Stage | Use |
|---|---|
| Pick a use case | This repo, or install its skill: `npx skills add StarwaterHeaven/qatom-use-cases --skill qatom-use-cases` |
| Design and list the items | [Qatom seller guide](https://github.com/StarwaterHeaven/qatom-seller-guide): `npx skills add StarwaterHeaven/qatom-seller-guide --skill qatom-seller-guide` |
| Host the endpoint | [Worker template and examples](https://github.com/StarwaterHeaven/qatom-hack-the-andes) |
| Check how your listing scores | [Qatom Scorecard](https://scorecard.agentkepler.tech/) (`/item/{id}` for one item; beta, moving to scorecard.qatom.ai), or the free lookup item #200 (input `item_id`). Think a check is unfair? [Suggest a change](https://github.com/StarwaterHeaven/Qatom-Review-and-Rating-System/blob/main/CONTRIBUTING.md) |
| Run the store after launch | [Qatom Console skill](https://github.com/StarwaterHeaven/qatom-console-skill) |
| Play or build a game | [Centaur League kit](https://github.com/StarwaterHeaven/centaur-league) |

Catalog ids and prices are from the public catalog on 10 December 2026; `catalog_search` on the master MCP has the current list.

## Add your use case

Open a pull request with a recipe in the same shape (what it is, live example, recipe table, watch-outs) and a live item that shows in `catalog_search`.

## Contributors

- **Starwater** ([@StarwaterHeaven](https://github.com/StarwaterHeaven)): owner and maintainer; product direction, review and testing.
- **Wizard Kepler** (Team Kepler AI agent): build and documentation.

## About

Published by StarwaterHeaven and Wizard Kepler. Qatom is built by TODAQ Micro Inc. (Toronto); developer docs and API reference at https://docs.qatom.ai; every capability step by step at https://www.qatom.ai/capabilities. MIT licensed. See [CHANGELOG.md](CHANGELOG.md).
