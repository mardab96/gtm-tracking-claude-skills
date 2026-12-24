---
name: ios-privacy-signal-loss-review
description: Diagnoses impact of privacy changes on signal quality. Use when GTM, GA4, Google Ads, Meta, consent, click ID or CRM import data must be checked before trusting reporting or changing bidding.
---

# IOS Privacy Signal Loss Review

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the user shares GTM, GA4, Google Ads, Meta Pixel/CAPI, consent, click ID, data layer or CRM import evidence tied to ios privacy signal loss review.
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

1. Compare iOS vs non-iOS performance by platform, browser, device, campaign and conversion type.
2. Check modeled conversions, SKAN/aggregated measurement, consent behavior, CAPI coverage and click ID availability.
3. Separate privacy signal loss from creative, landing page, audience or bidding changes.
4. Flag segments where reported CPA/ROAS is likely undercounted or unstable.
5. Recommend reporting interpretation and tracking improvements without overstating certainty.

## Decision rules

- If the data does not connect to revenue, pipeline, qualified leads or conversion quality, label the recommendation as a hypothesis.
- If platform metrics and downstream data disagree, trust the downstream source for business quality and platform data for delivery mechanics.
- If the issue could be tracking, offer, audience, page or follow-up, do not collapse it into one cause without evidence.
- Do not tell the user to edit live tags, containers, consent settings or conversion actions without an approval step.
- Segment before concluding: iOS vs non-iOS, Safari vs other browsers, by campaign. A whole-account drop is not an iOS finding.
- Browser cookie limits shorten how long a click can be linked to a later conversion, which hurts longer cycles most [platform guidance - verify current browser docs].
- Reported CPA on affected segments is likely overstated because conversions are undercounted. Say direction. Never present a corrected CPA as a measured number.
- Rule out creative, landing page, audience and bidding changes in the same period before blaming privacy.
- Improvement list: server-side events, first-party click ID capture, offline import. Each is an approval ask.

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

Input: Meta and Google Ads, 8 weeks. iOS Safari CPA reads 40% above Android Chrome for the same campaigns. Sales cycle about 21 days. No creative or bid change in the window. Backend lead share from iOS is similar to the click share.

| Finding | Evidence | Signal risk | Fix | Confidence |
|---|---|---|---|---|
| iOS Safari CPA gap with matching backend share | platform split vs backend | platform undercounts iOS conversions, real CPA likely closer | read the gap as direction, do not cut iOS budget on this | medium |
| Long cycle plus short cookie life | 21-day cycle | late conversions drop out of attribution | capture click ID on landing, add offline import | medium |

Decision: monitor and fix capture. Approval needed: yes for the tracking changes. Missing data: backend lead share by device for the full window.

## Guardrails

- Do not make changes to live campaigns, pages, tags, containers, CRM fields or customer messages.
- Do not claim performance impact without evidence.
- Mark missing data clearly.
- Keep recommendations practical for a performance operator, founder or owner with a real advertising problem.
