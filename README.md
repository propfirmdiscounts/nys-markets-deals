# NYS Markets Discount Code, Deals History & Dataset

As of December 2026, the verified NYS Markets discount code is PFD — 75% OFF, which can be applied on the checkout page anytime. The newest is "Discount Increased (code PFD)".

> NYS Markets spans Forex and CFD, futures, perpetuals and stocks, and this profile keeps that breadth readable with company information, contact details, trader reviews and regular fees by market, account type and size. One Rule, Turbo, Flex, Instant and Instant Daily routes sit alongside The Bee and Thunder accounts, each with profit target, drawdown, consistency and payout rules to check against your trading style. Current deals and discount codes are listed on the separate NYS Markets deals page.
>
> — NYS Markets, in its own description on [its Trustpilot profile](https://www.trustpilot.com/review/nysmarkets.com)

- Code: PFD
- Discount: 75% off (what the code takes off the firm's newest deal; it applies to every NYS Markets deal, whatever form that deal is stated in)
- Valid: Standing code — no published expiry date
- Last deal published: 2026-12-12
- Trustpilot: [3.6/5 (3806 reviews)](https://www.trustpilot.com/review/nysmarkets.com)
- GitHub repository: [NYS Markets Discount Code & Deals History Repository](https://github.com/propfirmdiscounts/nys-markets-deals)
- Activate: [Activate NYS Markets Discount Code](https://propfirmdiscount.com/go/nys-markets)
- Firm page: [NYS Markets Page on PropFirmDiscount](https://propfirmdiscount.com/prop-firm/nys-markets/)
- Full dataset: [All Prop Firm Discount Codes Dataset](https://github.com/propfirmdiscounts/prop-firm-discount-codes)
- Code record: [NYS Markets API Record](https://propfirmdiscount.com/api/prop-firm-codes/)

## Latest NYS Markets deal: Discount Increased (code PFD)

- Published: 2026-12-12
- Offer ends: Ended
- Offer: 75% off
- Scope: All Accounts
- Code: PFD
- Deal page: [NYS Markets Deal Page](https://propfirmdiscount.com/deals/nys-markets/nys-markets-discount-increased-75-off-all-accounts/)

## NYS Markets Discount Code & Deals History FAQ

**What is the NYS Markets discount code?**

PFD. It is verified by PropFirmDiscount.com and takes 75% off NYS Markets challenges and accounts.

**Does the NYS Markets discount code expire?**

No. It is a standing code — there is no start date and no end date. Promotional deals are separate and are dated individually; the current one is listed above.

**How much is the current NYS Markets deal?**

**Discount Increased (code PFD)** — published 2026-12-12. Offer ends: Ended. The offer is 75% off.

---

## NYS Markets Deals History

Total deals tracked: **5**

### 2026 (5 deals)

| Deal Date | Title | Discount | Expires | Event | Deal Link |
|---|---|---|---|---|---|
| 2026-12-12 | NYS Markets: Discount Increased (code PFD) | 75% off | Ended | — | [View Deal](https://propfirmdiscount.com/deals/nys-markets/nys-markets-discount-increased-75-off-all-accounts/) |
| 2026-12-12 | NYS Markets: Standing Saving Open (code PFD) | 65% off | 2026-12-12 (ended) | — | [View Deal](https://propfirmdiscount.com/deals/nys-markets/nys-markets-65-off-all-accounts/) |
| 2026-12-07 | NYS Markets: Final 24 Hours (code PFD) | 70% off | 2026-12-08 (ended) | Flash Sale | [View Deal](https://propfirmdiscount.com/deals/nys-markets/nys-markets-final-24-hours-70-off-accounts/) |
| 2026-11-30 | NYS Markets: Cyber Monday Extension (code PFD) | 75% off | 2026-12-10 (ended) | Cyber Monday | [View Deal](https://propfirmdiscount.com/deals/nys-markets/nys-markets-cyber-monday-75-off-all-accounts/) |
| 2026-11-13 | NYS Markets: Black Friday Starts Early (code PFD) | 70% off | Ended | Black Friday | [View Deal](https://propfirmdiscount.com/deals/nys-markets/nys-markets-black-friday-70-off-all-accounts/) |

---

## About the NYS Markets Discount Code & Deals History Dataset

This repository mirrors every deal **NYS Markets** has published on PropFirmDiscount.com, regenerated from the live API.

- Data source: [PropFirmDiscount.com](https://propfirmdiscount.com)
- Prop firm profile: [NYS Markets Profile](https://propfirmdiscount.com/prop-firm/nys-markets/)
- All firms: [All Prop Firms Directory](https://github.com/propfirmdiscounts/prop-firm-discount-codes)

## NYS Markets Deals History Dataset: Field Definitions

One row per deal. The first fields are the observation exactly as the
PropFirmDiscount API returns it; the firm's own code fields and the
links are appended after, in the order below.

| Field | Meaning |
|---|---|
| `deal_id` | The deal's id on PropFirmDiscount. |
| `title` | The deal's headline. |
| `offer_type` | The kind of offer as recorded on the site. |
| `discount_value` | How this deal is stated on the site, in whatever form the firm uses: a percentage (`50%`), a price (`$39`), a BOGO (`Buy 1 Get 1`), a freebie (`Free Reset`). Not the code's rate. |
| `scope` | What the deal covers. |
| `date_published` | The date this deal went live. |
| `date_exp` | Expiry as the site states it: an ISO date, `Limited time`, or `Ended`. |
| `event` | The seasonal campaign this deal was tagged with on the site (`Halloween`, `Black Friday`), or `null` when it belongs to no event. The event never changes what the deal is worth — it names the occasion the deal was run for. |
| `last_verified` | The date this deal's details were last checked. |
| `post_url` | This deal's page on PropFirmDiscount. A deal carrying its own campaign code shows that code there. |
| `prop_firm` | Firm name. |
| `prop_firm_slug` | Firm slug. |
| `standing_code` | The firm's discount code. It works any time, has no end date, and is identical on every row because it belongs to the firm rather than to the dated deal on that row. |
| `standing_discount` | The rate `standing_code` gives. It is not `discount_value` when this deal is a separate promotion. |
| `activation_link` | Where to redeem `standing_code`. |
| `firm_page_url` | The firm's page: current deals, and the code as a person sees it. |
| `code` | Present only where this deal redeems `standing_code`, and then equal to it. Absent where the deal carries its own limited-time campaign code — that code lives on the deal page at `post_url` and is deliberately not republished here. |
| `code_state` | `standing` where `code` is present. |

To state this firm's offer: the code is `standing_code`, worth
`standing_discount`, redeemed at `activation_link`. For a specific
promotion, `discount_value` and `date_exp` describe that deal, and
`post_url` is its page.

## Data Freshness & Verification

Deal history above is the source of truth for what changed and when. The
standing code is re-verified by the PropFirmDiscount team; campaign codes
come and go with each promotion. The most recent deal date carried in this
file is the `Last deal published` value above.

## Data License

Data © PropFirmDiscount. Codes may be referenced with attribution and a link to [PropFirmDiscount.com](https://propfirmdiscount.com).
