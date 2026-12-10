# Commission and revenue-share runs: a statement checked, then paid split at source

**What it is:** a month's commission statement, checked line by line against the payee's own records, then paid in one go with every line tagged with its deal. Each payee's share is paid straight into its own wallet ("split at source"), disputed lines are held back and settled separately, and chargebacks come back as their own linked lines. It suits channel sales (technology service distributors, agents and advisors), affiliate and creator programmes, royalties and any statement-based payout.

## Live example: Commission Rail for SenderoCloud (demo, live 6–7 Dec 2026)

A live demo at https://commission-demo.agentkepler.tech, built for SenderoCloud, a technology advisor that sells through a distributor (a TSD) on a vendor's behalf. Statement S-2026-11 covers nine fictitious deals from a fictitious vendor, paid with real money at 1/1000 scale. Seller **Commission Rail (Demo)**. Watch page: https://commission-demo.agentkepler.tech/run/S-2026-11

| Line type | Distributor's override (15%) | Advisor's share | Prices (distributor / advisor) |
|---|---|---|---|
| Plan A monthly residual | #274 | #275 | 0.090 / 0.510 |
| Plan B monthly residual | #276 | #277 | 0.060 / 0.340 |
| Plan C monthly residual | #278 | #279 | 0.030 / 0.170 |
| New-logo SPIFF | #280 | #281 | 0.150 / 0.850 |
| Chargeback reversal, Plan C | #282 | #283 | 0.030 / 0.170 (paid back to the vendor) |

Each item requires `statement_id` and `deal_id` (optional `line_type`). The live run on 7 Dec paid 20 lines, 4.60 in all, as 20 transactions: distributor 0.66, SenderoCloud 3.74, vendor recovered 0.20 from a chargeback.

## How a run works

1. **Check the statement.** The vendor's statement is compared with the advisor's own expected lines. Everything that matches is due; a line that doesn't (deal D-105 in the demo) is pulled out as a **dispute** and left out of the payment.
2. **The vendor's agent pays the month**: `GET /api/due?payer=vendor` lists the matching lines; it adds each to one cart (`cart_add_item` with the line's item and arguments) and pays once with `cart_pay`, one approval for all of it.
3. **Qatom calls the endpoint once per line** with the deal id and the line's transaction id; the run page ticks each deal paid, both shares each.
4. **The dispute settles separately**: once the vendor accepts the correction (`POST /api/dispute/accept`), the settlement lines are due and paid as their own cart.
5. **A chargeback reverses only what it must**: when a deal is cancelled, the distributor and the advisor each pay back their share as its own line linked to the deal (`/api/due?payer=tsd`, `?payer=adv`).
6. **Triggers ride on the data**: the next version of the demo flags a deal with two or fewer payments left on its term and tells the advisor to start the renewal conversation (built and tested, not yet deployed on 10 Dec).

## Recipe

| Step | Do |
|---|---|
| Items | One item per **line type and payee** (a residual's override, a residual's advisor share, a SPIFF, a chargeback). Each item's wallet belongs to that payee, so the money is split at source, not redistributed later |
| Inputs | `statement_id` and `deal_id` required; every line carries them to the endpoint and to both parties' records |
| Check before paying | A rules check against the payee's expected lines, run before the cart is built; disputed lines never enter the cart |
| Variable amounts | Today one item has one price, so the demo uses fixed-price lines. Real statements need per-line amounts; variable-amount lines are a feature this demo asked Qatom for. Until then, use one item per standard amount, or a fee schedule whose amounts are fixed |
| What is due | A free URL per payer listing the lines due, with item ids and arguments, so the paying agent builds the cart from the statement, not from a prompt |
| Record page | One page per statement: each deal, each share, its status (paid, disputed, charged back) and Qatom transaction |
| Production | Each payee is its own Qatom seller account; the vendor pays from its own wallet within its own limits, and payees return chargebacks from theirs |

## How each party gets paid

- **The advisor** (SenderoCloud) is paid its share per line, the moment the vendor pays, into its own wallet, with the deal id on every payment, instead of waiting for a pass-through from the distributor.
- **The distributor** is paid its override the same way, from the same payment, with the same tags.
- **The vendor** pays once per statement with one approval, and gets chargebacks back as linked lines it can reconcile.
- **Whoever runs the rail** (an orchestration partner, or the distributor itself) can take a fee as its own line type or as a distribution on an item's wallet.

## Watch-outs

- **25 lines per cart today** is about 11 deals with two payees each. Larger enterprise carts (one approval, one transfer, one receipt for hundreds of lines) are on Qatom's roadmap; until then, split the statement into carts.
- Lines are paid one after another; show the payer a live page while the cart runs.
- In the demo one wallet pays as every party, and the payees' wallets are item wallets in one demo account. Say so whenever you show it.

## Related

- Recipe 13 (batch payments in one cart) for the per-unit pattern this builds on.
- [After the sale](../solutions/after-the-sale.md) for distributions and payouts.
