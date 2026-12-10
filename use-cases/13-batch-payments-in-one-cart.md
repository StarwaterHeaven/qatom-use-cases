# Batch payments in one cart: every unit on its own line

**What it is:** a business pays for a batch of units at once (the tyres in a consignment, the claims in a co-op period, the parcels in a shipment) and every unit's identifier travels with its payment. Each party in the chain pays its own share per unit; the platform that keeps the record learns exactly which units each payment covers. It suits value chains where several companies each owe a per-unit fee to one platform: end-of-life tyres, automotive co-op marketing claims, pharmaceutical and defence supply chains.

## Live example: SANDSphere tyre consignment (demo, real money, fictitious tyres)

A live demo at https://sandsphere-demo.agentkepler.tech for SANDSphere, an end-of-life tyre chain-of-custody platform. SANDSphere keeps the record (identity, custody, reconciliation, certificates); Qatom moves the money. Seller **Sandsphere Tire (Demo)**.

| id | Item | Price per tyre | Who pays |
|---|---|---|---|
| 242 | Certificate share, generator | 0.120 | The tyre generator (the shop or fleet that pulled the tyres) |
| 243 | Certificate share, hauler | 0.040 | The hauler |
| 244 | Hub intake | 0.100 | The consolidation hub, per tyre received |
| 245 | Processor: certificate share and conversion | 0.260 | The processor (0.16 certificate share plus 0.10 conversion record) |

Each item requires `consignment_id` and `tire_id` (the sidewall id). The certificate of disposal shows as issued once the generator, hauler and processor have paid for every reconciled tyre.

**Try it** (real money, 0.04 to 0.26 a tyre): ask your agent to read `https://sandsphere-demo.agentkepler.tech/skill.md` and pay the hauler's share of consignment C-0001.

## How a batch is paid

1. **The payer's agent asks what is due**: `GET /api/due?role=hauler&consignment=C-0001` returns the item id, the price per tyre, the tyre ids still due and the total. Free, read-only, no Qatom transaction.
2. **It builds one cart**: one `cart_add_item` per tyre, each with `consignment_id` and that tyre's `tire_id`.
3. **It pays once**: `cart_pay` from the payer's agent wallet, with **one approval** for the whole cart (none if the total is within the payer's auto-approve limit).
4. **Qatom calls the endpoint once per line**, with that line's tyre id, the item's fulfilment header and the line's own `X-Qatom-Transaction-Id`. The endpoint marks that tyre paid for that charge, refuses a duplicate, a tyre not on the consignment or one the hub never received (and flags it for refund), and counts nothing twice.
5. **The agent checks `/api/due` again** (now 0) and the consignment page shows every tyre paid.

## Recipe

| Step | Do |
|---|---|
| Items | One catalog item per **payment type** (a role's fee, a claim type), priced per unit. Never one item per unit |
| Inputs | The unit's identifier and the batch id as **required** inputs, with a `pattern`; validate both in the endpoint too |
| What is due | A free, read-only URL per payer and batch that lists the unit ids still owed, the item id and the total, so the payer's agent builds the cart from your record, not from memory |
| Endpoint | Record each line once per transaction id and per unit; a duplicate or unknown unit answers 200 with `ok: false` and a reason (a refund case for you), never a silent double count |
| Batch size | A cart holds 25 lines today (20 of one item per line, 50 units in all). Split bigger batches into several carts, each still one approval |
| Record page | A page per batch showing each unit, who has paid which share, and the Qatom transaction for each |
| Honesty | Real money in demos, fictitious units, and the page says which is which |

## How each party gets paid

- **The platform** (here SANDSphere) is the seller: every per-unit fee lands in the wallet of the item for that payment type, and a standing distribution sweeps it to the platform's main wallet. Its own Qatom costs are Credits on its plan: 1 per settled line, plus 0.1 per line added to a cart.
- **The payers** (generator, hauler, hub, processor) pay only for their own units, from wallets with hard limits, and each receives a receipt and transaction ids it can reconcile line by line.
- **Downstream shares** (a regulator's levy, a partner's cut) are a distribution on the item's wallet, by percentage, to up to 200 recipients.

## Watch-outs (seen 3–4 Nov 2026)

- **25 lines per cart.** A 50-tyre test cart was refused at line 26 and discarded unpaid. Size consignments or split carts. Larger "enterprise carts" (one approval, one transfer, one receipt and one call carrying every line) are on Qatom's roadmap.
- **A failed line in a cart was not charged**, while a single `agent_checkout` whose delivery failed was. Test the fulfilment header with one real line before a full batch.
- **Lines dispatch one after another**, about 0.4 seconds each; a 25-line cart took about 10 seconds. Long carts may need more than one `cart_pay` call with the same approval.
- `cart_add_item` returns the whole cart each time, so very long carts are chatty for the agent; payment's API also accepts several lines in one call.

## Variations

- **Co-op marketing claims** (automotive dealers): one item per claim type, the claim id as a required input; the manufacturer's agent pays a period's approved claims in one cart. A rules check that pulls disputed lines out before paying is the same shape as recipe 14.
- **Certificates that move along a chain**: the earlier SANDSphere certificate demo (#230–#235, #239–#241) issues a tyre lifecycle certificate as a TODA file and moves it party to party, each step a paid or free item.
