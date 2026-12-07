# Social Fetch coupon: no working code exists right now — current plan prices, the annual discount, and how to size a tier to your request volume

There is no Social Fetch coupon code, and no code field at checkout waiting for one. Social Fetch runs its discounts as automatic bonuses applied to the bill, never as promo codes. The last one, a double-credit Black Friday promotion, closed at 08:00 UTC on 1 December 2026, and the vendor's own page now says "The Black Friday sale has ended," alongside the line that was already there before the deadline: it wouldn't be extended.

So today you pay list price. Starter is $29 a month or $310 a year, Growth $79 or $850, Scale $225 or $2,430, and credit packs run from $14 to $379 as one-time purchases. Annual billing takes about 10% off. The decision left to make is whether the tier you're looking at matches your actual request volume, and whether a pack beats a subscription for the way you work.

> **Quick pick.** If you don't know your volume yet, start on Starter, monthly, at $29 for 18,000 credits — roughly 600 requests a day. Per-credit rates barely move between tiers, so paying more buys headroom, not a better unit price. If your work comes in bursts with no monthly rhythm, skip the subscription and take the $59 Growth pack: 25,000 credits that never expire.
>
> 👉 [See the current plan prices and the free signup credits](https://socialfetch.dev/r/cash20)

## Every plan and credit pack, at list price

Social Fetch sells public social data as JSON: profiles, posts, comments, transcripts and search results, pulled from what the vendor describes as 87 platforms behind a single key, through a REST API or a hosted MCP server for AI agents. Billing is credit-based, and the working rule is one credit per request on most endpoints, with the exact cost of each endpoint listed in the docs and returned in the response as `meta.creditsCharged`.

| Plan | Credits per month | Monthly | Annual | Purchase |
| --- | --- | --- | --- | --- |
| Starter | 18,000 | $29 | $310 | [Start on Starter](https://socialfetch.dev/r/cash20) |
| Growth | 50,000 | $79 | $850 | [Start on Growth](https://socialfetch.dev/r/cash20) |
| Scale | 150,000 | $225 | $2,430 | [Start on Scale](https://socialfetch.dev/r/cash20) |
| Enterprise | Custom, from 1M credits | Custom | Custom | [Ask about enterprise terms](https://socialfetch.dev/r/cash20) |

Seats are included with the plan: 1 on Starter, 5 on Growth, 25 on Scale. Growth and Scale can add seats at $5 each per month. A workspace shares one balance and one bill, so a team of four fits on Growth without buying anything extra.

Credit packs are the pay-as-you-go side of the same account. No plan required, and the credits don't expire.

| Pack | Credits | Price | Per 1,000 credits | Purchase |
| --- | --- | --- | --- | --- |
| Starter | 1,000 | $14 | $14.00 | [Buy the Starter pack](https://socialfetch.dev/r/cash20) |
| Project | 5,000 | $29 | $5.80 | [Buy the Project pack](https://socialfetch.dev/r/cash20) |
| Growth | 25,000 | $59 | $2.36 | [Buy the Growth pack](https://socialfetch.dev/r/cash20) |
| Scale | 230,000 | $379 | $1.64 | [Buy the Scale pack](https://socialfetch.dev/r/cash20) |

New accounts start with 100 free credits, no card required. Saving a card adds 250 more without charging anything.

## What the Black Friday sale actually gave away

The promotion ran from 19 November 2026 to 1 December 2026, 08:00 UTC, and it never involved a code. Every bonus applied at checkout on its own.

On monthly plans, the first month's included credits were doubled: Starter 18,000 to 36,000, Growth 50,000 to 100,000, Scale 150,000 to 300,000. On annual plans, the first three months were doubled, for a total of 54,000, 150,000 and 450,000 extra credits across the three tiers. The $59 Growth pack went from 25,000 credits to 50,000, and the $379 Scale pack went from 230,000 to 280,000 during the window. Prices never moved; the sale added credits on top of the same list price.

Three conditions shaped who could use it. Existing plans, the Starter pack, refill packs and auto top-up were excluded. Each workspace could claim it once: one doubled plan, plus one of each pack deal. And it couldn't be stacked with any other offer — on the Growth pack, the sale bonus replaced the first-purchase bonus rather than adding to it.

Nothing on the site suggests a replacement promotion or an extension. The Black Friday page now redirects buyers to the pricing page "at the same prices as during the sale," which is accurate in the sense that the prices were never discounted in the first place.

## The annual discount is about 10%, and it's no bigger on the top tier

Annual billing is the only discount available today, and it's smaller than the sticker difference suggests.

| Plan | Per 1,000 credits, monthly | Per 1,000 credits, annual | Effective monthly cost, annual |
| --- | --- | --- | --- |
| Starter | $1.61 | $1.44 | $25.83 |
| Growth | $1.58 | $1.42 | $70.83 |
| Scale | $1.50 | $1.35 | $202.50 |

In absolute terms: Starter saves $38 a year ($348 paid monthly versus $310 annually), Growth saves $98 ($948 versus $850), Scale saves $270 ($2,700 versus $2,430). That's 10.9%, 10.3% and 10% respectively. Taking the cheaper monthly price and paying for twelve months gets you within a few dozen dollars of the annual rate, which makes annual a reasonable bet only once you've confirmed you'll stay.

Moving up a tier is a worse deal per credit than most people assume. Starter to Scale on monthly billing moves the unit price from $1.61 to $1.50 per 1,000 credits, under 7%. You upgrade for the ceiling and the seats, not for a volume discount.

👉 [Compare what each annual plan costs](https://socialfetch.dev/r/cash20)

## How many credits your workload will actually burn

One credit equals one request on most endpoints, so monthly credits divided by 30 gives you a daily request budget. Starter's 18,000 credits cover about 600 requests a day. Growth's 50,000 cover roughly 1,600. Scale's 150,000 cover 5,000.

A profile lookup, a post fetch and a comment page each count as a request. An enrichment job that pulls a profile plus its last twenty posts costs twenty-one credits per account, so 1,000 accounts means 21,000 credits — Starter's whole month for one batch. Search endpoints and transcripts are worth checking against the docs before you commit, since the per-endpoint cost is stated there and reported back in each response.

Two details affect the arithmetic more than they look like they should. The first: annual plans carry unused credits into the next month, up to one month's allowance. Monthly plans don't roll over at all. If your usage is spiky within a month, the rollover on an annual plan quietly absorbs the spikes that a monthly plan would waste.

The second: "zero credits if it fails" comes with an asterisk. Requests that error out cost nothing, but a lookup that returns `not_found`, `private` or `restricted` is a successful 200 response and does cost credits. Scraping a list of handles where 30% have gone private or never existed means paying for those misses. Budget for the miss rate, not the hit rate.

## Packs versus subscription: the break-even sits near 12,300 credits a month

Packs cost more per credit than any plan. The Growth pack's $59 for 25,000 works out to $2.36 per 1,000, against $1.61 on Starter and $1.35 on the annual Scale plan. What you buy with that premium is permanence: no monthly fee, no reset, no expiry.

That makes the comparison simple once you know your volume. At $2.36 per 1,000, $29 of pack credits buys roughly 12,300 credits. Above that monthly figure, the Starter plan is cheaper; below it, packs win because you aren't paying for credits you won't use before they reset.

Among the packs themselves, only one is worth considering for real work. At $59 for 25,000 credits, the Growth pack beats two Project packs ($58 for 10,000 credits) on every measure. The $14 Starter pack at $14 per 1,000 credits exists for topping up a handful of requests, and the Scale pack at $1.64 per 1,000 is the cheapest pay-as-you-go rate on the page, though a monthly Scale plan at $1.50 per 1,000 undercuts it if you're billing every month anyway.

👉 [Buy the $59 Growth credit pack](https://socialfetch.dev/r/cash20)

## Two things to confirm before you pay

The refund terms matter more than usual here. A refund ends the plan and cancels its credits, and the sale page stated the same applies to any bonus credits attached to it. The full conditions live in the Terms, and no source states a fixed refund window, so read them before you commit to an annual plan rather than after.

Auto-refill is the other one. Once a payment method is on file, refill packs can be purchased automatically when the balance runs low. That's convenient until a runaway job drains the balance and triggers three top-ups overnight. Empty balances return a `402 insufficient_credits` on metered routes, so caps matter if anything you build runs unattended.

## Questions people ask about a Social Fetch coupon

**Is there a promo code or coupon code anywhere?** No. Social Fetch applies discounts automatically at checkout and has never published a code. Any site offering a "Social Fetch coupon code" is either recycling the expired Black Friday promotion or inventing one.

**Will the sale be extended?** The official page said it wouldn't be, and it ended at 08:00 UTC on 1 December 2026. No successor promotion has been announced.

**Does the price go up when my plan renews?** The renewal price is the price you signed up at. Annual plans renew at $310, $850 or $2,430; monthly plans renew at $29, $79 or $225.

**Do failed requests cost credits?** Genuine errors don't. Lookups that come back empty, private or restricted do, because they return a 200. `GET /v1/whoami` and `GET /v1/balance` are always free.

**Is there a free trial?** No trial is listed. New accounts get 100 free credits without a card, plus 250 if you save one.

**Can I get a refund partway through an annual plan?** A refund ends the plan and its credits. The Terms hold the details on how partial periods are handled, and nothing published states a pro-rated figure.

## Which one to buy

If you'll run roughly 600 requests a day or fewer, Starter monthly at $29 is enough, and the 18,000 credits will tell you within four weeks whether you need more. Teams already pushing past 1,600 requests a day should go straight to Growth at $79, where the five included seats cover most small teams without add-ons. Above 5,000 requests a day, Scale's 150,000 credits and 25 seats are the only tier that fits, and its annual rate of $1.35 per 1,000 is the best unit price on the page.

For one-off projects, batch enrichment or anything that doesn't run every month, buy the $59 Growth pack and skip the subscription entirely. Before checkout, confirm two numbers: your expected monthly credit burn including lookups that come back empty, and whether annual rollover is worth locking in a year for a 10% saving.

👉 [Start on the plan that matches your request volume](https://socialfetch.dev/r/cash20)
