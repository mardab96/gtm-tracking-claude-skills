---
name: server-side-tagging-feasibility-review
description: Evaluates whether sGTM is worth it and what needs to move first. Use when GTM, GA4, Google Ads, Meta, consent, click ID or CRM import data must be checked before trusting reporting or changing bidding.
---

# Server Side Tagging Feasibility Review

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the user shares GTM, GA4, Google Ads, Meta Pixel/CAPI, consent, click ID, data layer or CRM import evidence tied to server side tagging feasibility review.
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

1. Clarify the reason for sGTM: control, durability, CAPI, consent, first-party endpoint, performance or data governance.
2. Inventory current browser tags, server events, consent setup, data layer and business-critical events.
3. Estimate implementation complexity, maintenance owner, hosting cost and debugging capability.
4. Identify which events should move first and which should stay browser-side.
5. Recommend do now, later, do not do, or run a limited proof of concept.

## Decision rules

- If the data does not connect to revenue, pipeline, qualified leads or conversion quality, label the recommendation as a hypothesis.
- If platform metrics and downstream data disagree, trust the downstream source for business quality and platform data for delivery mechanics.
- If the issue could be tracking, offer, audience, page or follow-up, do not collapse it into one cause without evidence.
- Do not tell the user to edit live tags, containers, consent settings or conversion actions without an approval step.
- Start from the reason. Control, durability, CAPI, consent and first-party endpoint are different goals with different first steps.
- sGTM adds a hosted service with a cost and an owner. No named maintenance owner means do not start.
- Move events by value: the events used for optimization (purchase, qualified lead) first. Everything else stays browser-side until proven.
- A limited proof of concept (one event, one platform, test traffic) beats a full migration plan. Define what result would stop it.
- Consent applies to server events too. Server-side does not bypass it.
- Cost figures come from the user's own hosting quote. Say `[MISSING - to verify]` if none.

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

Input: ecommerce shop, goal is "better Meta match". One developer part time, no owner for hosting, Meta CAPI already live through a plugin. Hosting quote not provided.

| Option | Fit | Reason |
|---|---|---|
| Full sGTM migration | do not do now | no maintenance owner, goal already served by the plugin CAPI |
| Limited proof of concept | later | one event (Purchase) to one platform on test traffic, after a named owner exists |
| Fix plugin CAPI deduplication | do now | cheaper path to the stated goal |

Decision: do not do now, revisit when an owner and a quote exist. Approval needed: no for the review, yes for any hosting spend. Missing data: hosting quote `[MISSING - to verify]`.

## Guardrails

- Do not make changes to live campaigns, pages, tags, containers, CRM fields or customer messages.
- Do not claim performance impact without evidence.
- Mark missing data clearly.
- Keep recommendations practical for a performance operator, founder or owner with a real advertising problem.
