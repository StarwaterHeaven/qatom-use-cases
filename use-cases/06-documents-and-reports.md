# Documents and reports

**What it is:** sell a report per call, either as the file itself or as a short-lived download link. A free metadata call lets an agent decide before it pays.

## Live example

**Harcourt NAV Report** (#193, Harcourt Capital Services, 15.000): the full research report on one listed miner, as a PDF.

- Input: `ticker` only, any listing symbol; coverage in `llms.txt`.
- Returns `view_url` and `download_url`, valid 24 hours and for that company only. The agent can read the PDF itself or pass the link to its human.
- Free before paying: the published figure at `reports.harcourtvaluations.ai/nav-query/{ticker}` (it also confirms coverage) and a free sample report.
- The description routes buyers who only need the number to the 1.000 query (#24), and warns that an unknown ticker is still charged.

Also live: **FaithScreen: Deep Screen a company** (#267, 1.500): slow research sold well. The paid call returns a report link at once and says results usually take 2–5 minutes; a free item fetches the finished report; the description carries a not-advice line.

## Recipe

| Step | Do |
|---|---|
| Identity | Stable slug per report (`ev-battery-supply-2026`); aliases ISBN, DOI, prior slugs, short title |
| Free item | Title, date, edition, pages, abstract, table of contents, price tier, licence terms |
| Paid answer | `download_url`, `expires_at`, `bytes`, `sha256`, `pages`, `edition` |
| Prices | One item per price tier (`$9`, `$29`, `$99`), each pinning its tier with a Not sensitive fulfilment parameter |
| Wrong tier | `400 wrong_tier` naming the right tool; make the tier unmistakable in `llms.txt`, the free call and each description, because a refused call can still be charged |
| Delivery | **Small files (up to 10 MiB): answer with the PDF itself.** Send `Content-Type: application/pdf` and `Content-Disposition: attachment; filename="<slug>.pdf"`; Qatom relays it to the buyer's agent, keeps it (scanned for malware) and gives the buyer a download link that works for 24 hours, shown as a Download button. **Larger files, longer access or download counting:** answer JSON with your own signed link |
| Storage | Sign links against your existing storage (R2, S3, your CMS) with a 15-minute expiry, or longer when buyers pay in carts |

Full worked example with schema and description: [seller guide, example A](https://github.com/StarwaterHeaven/qatom-seller-guide/blob/main/skills/qatom-seller-guide/references/worked-examples.md).

## Ask this first

Would agents rather buy **the data inside** the document? A mining report sold whole to people became a NAV calculation sold per call to agents (see [01](01-pay-per-call-calculation.md)). Keep the PDF as a sale to people by card, and sell agents the answer.

## Watch-outs

- Agents receive a delivered PDF as a file (up to about 4 MB) plus the link; many can read it, some can only pass the link on. When you answer with the file itself, carry `pages`, `edition` and a one-line summary in the free metadata item and the description, so an agent knows what it bought.
- Only PDF, ZIP and common image types get a kept download link, and only when the file's first bytes match its `Content-Type`.
- Audit sample pages and public previews so none gives away more than the free product.
