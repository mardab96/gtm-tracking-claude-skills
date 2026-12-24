---
name: meta-pixel-capi-signal-quality-audit
description: Reviews Pixel, Conversions API, event quality scores and deduplication. Use when GTM, GA4, Google Ads, Meta, consent, click ID or CRM import data must be checked before trusting reporting or changing bidding.
---

# Meta Pixel CAPI Signal Quality Audit

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the user shares GTM, GA4, Google Ads, Meta Pixel/CAPI, consent, click ID, data layer or CRM import evidence tied to meta pixel capi signal quality audit.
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

1. Inventory browser Pixel and CAPI events, sources, event names, event_id logic and match keys.
2. Check Event Match Quality, deduplication status, diagnostics, missing parameters and server/browser timing.
3. Compare Meta events with GA4, backend and GTM/debug data for the same window.
4. Flag duplicate, missing, delayed or low-match events that could affect optimization.
5. Recommend Pixel/CAPI fixes with approval gates and no live edits by default.

## Decision rules

- If the data does not connect to revenue, pipeline, qualified leads or conversion quality, label the recommendation as a hypothesis.
- If platform metrics and downstream data disagree, trust the downstream source for business quality and platform data for delivery mechanics.
- If the issue could be tracking, offer, audience, page or follow-up, do not collapse it into one cause without evidence.
- Do not tell the user to edit live tags, containers, consent settings or conversion actions without an approval step.
- Inventory events by source: Pixel, CAPI, partner integration. For each, check event_name, event_id and the match keys sent.
- Event Match Quality is a Meta-reported score per event. Read it for the events that are optimized, not the average [platform guidance - verify current docs].
- Deduplication works only with matching event_name and event_id on both paths. Check the deduplication diagnostic, then a real test event.
- Delayed server events can miss the optimization moment. Note the delay between action and server event.
- Never advise sending more personal fields without consent. Match quality does not outrank consent.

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

Input: Purchase and Lead events. Pixel plus a CAPI partner integration. Purchase EMQ shows "OK". CAPI Purchase arrives 20 minutes after the action. Deduplication diagnostic reports many events not deduplicated. Backend orders are below Meta purchases.

| Finding | Evidence | Signal risk | Fix | Confidence |
|---|---|---|---|---|
| Duplicate Purchase from two paths | diagnostic plus count above backend | optimization learns from inflated purchases | align event_id on both paths | high |
| Server event delayed 20 minutes | event timestamps | late signal | send at order time | medium |
| EMQ "OK" on Purchase | Events Manager | match coverage could improve | add hashed email where consent exists | low |

Decision: fix duplicates first. Approval needed: yes. Missing data: event_id in a test payload.

## Guardrails

- Do not make changes to live campaigns, pages, tags, containers, CRM fields or customer messages.
- Do not claim performance impact without evidence.
- Mark missing data clearly.
- Keep recommendations practical for a performance operator, founder or owner with a real advertising problem.
