---
name: ecommerce-data-layer-audit
description: Reviews purchase, item and checkout data layer quality. Use when GTM, GA4, Google Ads, Meta, consent, click ID or CRM import data must be checked before trusting reporting or changing bidding.
---

# Ecommerce Data Layer Audit

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the user shares GTM, GA4, Google Ads, Meta Pixel/CAPI, consent, click ID, data layer or CRM import evidence tied to ecommerce data layer audit.
- the next decision could change conversion actions, tags, triggers, event parameters, imports, consent checks or bidding signals.
- platform counts disagree with backend, CRM or debug traces, and the team needs to know which signal to trust.

Do not use this skill for broad analytics theory. Use it when tracking evidence, platform counts, debug traces or import data must be checked before an operator trusts the signal.

## Required input

- GTM container export, tag list, GA4 event list, Google Ads conversion actions, Meta Pixel/CAPI setup or screenshots.
- debug traces, preview screenshots, data layer examples, click IDs, consent state and recent tracking changes.
- platform reports for the same time window so browser, server, GA4 and ad platform counts can be compared.
- what decision the user is trying to make next: verify, debug, deduplicate, import offline conversions or assess readiness.
- If an input is missing, continue with a clearly marked assumption instead of inventing data.

## Analysis workflow

1. Inspect ecommerce events: view_item, add_to_cart, begin_checkout, purchase and refunds where relevant.
2. Check item array, item_id, item_name, price, quantity, currency, value, coupon, transaction_id and tax/shipping.
3. Compare dataLayer values with backend orders and platform purchase counts.
4. Flag missing item data, wrong value, duplicate transaction IDs or checkout step gaps.
5. Recommend data layer fixes with debug examples.

## Decision rules

- If the data does not connect to revenue, pipeline, qualified leads or conversion quality, label the recommendation as a hypothesis.
- If platform metrics and downstream data disagree, trust the downstream source for business quality and platform data for delivery mechanics.
- If the issue could be tracking, offer, audience, page or follow-up, do not collapse it into one cause without evidence.
- Do not tell the user to edit live tags, containers, consent settings or conversion actions without an approval step.
- Test with a real order, and test the cases that break: coupon applied, multiple quantities, a refund, and a currency other than the default.
- `value` must equal what the backend counts as revenue. Name the rule: includes or excludes tax and shipping, and say which one the ad platform should receive.
- `transaction_id` must be unique per order and stable across reloads.
- Item array fields (`item_id`, `price`, `quantity`) must be numeric where the platform expects numbers. A string price is a defect.
- Sample at least 5 orders across varied baskets before calling a field correct [heuristic].

## Output format

| Finding | Tracking evidence | Signal risk | Recommended fix or check | Confidence |
|---|---|---|---|---|
| Specific diagnostic claim | Data, screenshot, report, note or missing-data marker | Business or signal consequence | Smallest useful next step and owner | High / Medium / Low |

End with:

- `Decision:` fix / test / monitor / ask for data / do not act yet
- `Approval needed:` yes/no and what would change if approved
- `Missing data:` only the inputs that would materially change the recommendation

## Practical example

Illustrative made-up account, not a real advertiser.

Input: 5 test orders. Order 3 used coupon SAVE10 and quantity 2. Data layer `purchase` shows value 118.00 with `price` as the string "59.00", `quantity` 2. Backend order total 106.20 (coupon applied) plus 12 shipping = 118.20 paid.

| Finding | Evidence | Signal risk | Fix | Confidence |
|---|---|---|---|---|
| value ignores the coupon | 118.00 vs 106.20 merchandise net | revenue overstated in ads | send post-discount value, state tax and shipping rule | high |
| price is a string | order 3 payload | item reports may fail | cast to number | medium |
| transaction_id stable on reload | orders 1 to 5 | low | none | high |

Decision: fix. Approval needed: yes, data layer edit. Missing data: backend rule for shipping in revenue.

## Guardrails

- Do not make changes to live campaigns, pages, tags, containers, CRM fields or customer messages.
- Do not claim performance impact without evidence.
- Mark missing data clearly.
- Keep recommendations practical for a performance operator, founder or owner with a real advertising problem.
