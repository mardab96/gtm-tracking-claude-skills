---
name: click-id-and-utm-sanitization-check
description: Checks gclid, fbclid, UTM handling across pages and redirects. Use when GTM, GA4, Google Ads, Meta, consent, click ID or CRM import data must be checked before trusting reporting or changing bidding.
---

# Click Id And UTM Sanitization Check

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the user shares GTM, GA4, Google Ads, Meta Pixel/CAPI, consent, click ID, data layer or CRM import evidence tied to click id and utm sanitization check.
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

1. Trace gclid, wbraid, gbraid, fbclid and UTMs from ad click to landing page, redirects, forms and CRM.
2. Check whether parameters survive redirects, canonicalization, cookie banners, form submissions and cross-domain steps.
3. Inspect hidden fields, CRM fields, URL rewriting and attribution middleware.
4. Flag stripped, overwritten, malformed, duplicated or unmapped click IDs and UTMs.
5. Recommend preservation, capture or mapping fixes with test steps.

## Decision rules

- If the data does not connect to revenue, pipeline, qualified leads or conversion quality, label the recommendation as a hypothesis.
- If platform metrics and downstream data disagree, trust the downstream source for business quality and platform data for delivery mechanics.
- If the issue could be tracking, offer, audience, page or follow-up, do not collapse it into one cause without evidence.
- Do not tell the user to edit live tags, containers, consent settings or conversion actions without an approval step.
- Test by path, not by page: click a real test ad URL carrying gclid, gbraid or wbraid, fbclid and UTMs, then follow the whole path through redirects, consent banner, form and CRM. A parameter that is present on landing but absent in the CRM is lost.
- Case and encoding matter. A click ID that changed case or was URL-decoded twice will not match at import. Compare character by character, not by eye.
- A UTM that is overwritten after landing (second page view, internal link carrying UTMs) is a defect even if the first hit was right.
- Judge loss per path with at least 10 test clicks per entry URL, and report the share lost out of those, not a single anecdote [heuristic].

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

Input: 10 test clicks on one Google Ads landing URL with gclid and UTMs, followed to the CRM. 10 of 10 kept gclid on landing. 4 of 10 arrived via a redirect that dropped the query string, so gclid was empty in the CRM. 2 of 10 had utm_source overwritten by an internal link carrying `?utm_source=homepage`.

| Finding | Evidence | Signal risk | Fix | Confidence |
|---|---|---|---|---|
| Redirect drops query string | 4 of 10 test clicks, CRM gclid empty | offline import cannot match those leads | preserve parameters on the redirect rule, retest 10 clicks | high |
| Internal link overwrites utm_source | 2 of 10 | channel report shows "homepage" | remove UTMs from internal links | medium |

Decision: fix. Approval needed: yes, the redirect rule is a live site change. 10 clicks is a small sample, so rerun after the fix. Missing data: share of real traffic using the redirect path.

## Guardrails

- Do not make changes to live campaigns, pages, tags, containers, CRM fields or customer messages.
- Do not claim performance impact without evidence.
- Mark missing data clearly.
- Keep recommendations practical for a performance operator, founder or owner with a real advertising problem.
