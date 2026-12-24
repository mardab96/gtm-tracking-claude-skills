---
name: weekly-tracking-signal-readout
description: Produces a weekly tracking summary with confidence score and next actions. Use when GTM, GA4, Google Ads, Meta, consent, click ID or CRM import data must be checked before trusting reporting or changing bidding.
---

# Weekly Tracking Signal Readout

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the user shares GTM, GA4, Google Ads, Meta Pixel/CAPI, consent, click ID, data layer or CRM import evidence tied to weekly tracking signal readout.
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

1. Summarize changes in tags, consent, events, conversion actions, imports and diagnostics during the week.
2. Compare key event counts across GA4, ad platforms, backend and CRM for the same window.
3. Call out anomalies, duplicates, missing values, match-rate changes, import lag and consent impact.
4. Assign a tracking confidence score by platform and event.
5. Return approval asks, watch items and one highest-priority fix.

## Decision rules

- If the data does not connect to revenue, pipeline, qualified leads or conversion quality, label the recommendation as a hypothesis.
- If platform metrics and downstream data disagree, trust the downstream source for business quality and platform data for delivery mechanics.
- If the issue could be tracking, offer, audience, page or follow-up, do not collapse it into one cause without evidence.
- Do not tell the user to edit live tags, containers, consent settings or conversion actions without an approval step.
- Count-gap bands, measured on matured days only: platform count vs backend count differs by under 10% = normal; 10% to 25% = investigate; over 25% = untrusted for bidding until explained [heuristic]. This is the one home for these bands. Other tracking skills cite it.
- Mature-lag safeguard: leave out the last 7 days, or the longest conversion window in play if longer, from every comparison [heuristic]. Recent days are still filling in.
- Percent gaps need a base: with fewer than 100 backend conversions in the window, report absolute counts and say the percent is not stable [heuristic].
- One highest-priority fix only. A list of ten equal items is not a readout.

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

Input: week of 21 to 27 Sep, read on 12 Oct. Backend 212 orders. GA4 purchase 190. Google Ads purchase 171. Meta purchase 244. Checkout tag edited on 8 Oct. Last 7 days are excluded, so all counts are matured. Backend base is 212, above the 100 floor.

| Platform | Count | Gap vs backend | Band | Confidence |
|---|---|---|---|---|
| GA4 | 190 | -10.4% | investigate | medium |
| Google Ads | 171 | -19.3% | investigate | medium |
| Meta | 244 | +15.1% | investigate, more events than orders points to duplicates | low |

Highest-priority fix: Meta shows more purchases than the backend has orders. Check the Pixel and CAPI event_id match before anything else. Watch items: the 8 Oct checkout tag edit. Approval ask: none this week. Missing data: Meta deduplication diagnostics.

## Guardrails

- Do not make changes to live campaigns, pages, tags, containers, CRM fields or customer messages.
- Do not claim performance impact without evidence.
- Mark missing data clearly.
- Keep recommendations practical for a performance operator, founder or owner with a real advertising problem.
