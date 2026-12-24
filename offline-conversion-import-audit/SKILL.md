---
name: offline-conversion-import-audit
description: Reviews CRM offline import setup and match quality. Use when GTM, GA4, Google Ads, Meta, consent, click ID or CRM import data must be checked before trusting reporting or changing bidding.
---

# Offline Conversion Import Audit

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the user shares GTM, GA4, Google Ads, Meta Pixel/CAPI, consent, click ID, data layer or CRM import evidence tied to offline conversion import audit.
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

1. Map offline conversion source, CRM stages, upload schedule, click ID capture, hashing and match logic.
2. Check import lag, match rate, duplicate uploads, value mapping and primary/secondary role.
3. Compare uploaded conversions with CRM stage counts for the same window.
4. Flag missing click IDs, stale uploads, wrong conversion times, poor match rate and value errors.
5. Recommend import fixes and whether the signal is safe for bidding.

## Decision rules

- If the data does not connect to revenue, pipeline, qualified leads or conversion quality, label the recommendation as a hypothesis.
- If platform metrics and downstream data disagree, trust the downstream source for business quality and platform data for delivery mechanics.
- If the issue could be tracking, offer, audience, page or follow-up, do not collapse it into one cause without evidence.
- Do not tell the user to edit live tags, containers, consent settings or conversion actions without an approval step.
- Click ID capture is the first check: gclid or equivalent must be stored on the lead record at form time. No click ID at capture means no match later.
- Upload cadence vs bidding: stale uploads, for example weekly, feed the model late. State the delay in days.
- Match rate is the share of uploaded rows the platform accepted. Read it from the import diagnostics. A low match rate with a high capture rate points to format problems.
- Upload the conversion time as the real stage time, not the upload time.
- Imported actions go in as secondary until the import is stable. Promoting one to primary is an approval ask.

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

Input: CRM stage "Qualified" imported weekly. 120 leads in the window, 78 have a stored gclid (65%). Import diagnostics accept 61 of 78 uploaded rows. Conversion time set to upload time. Action is primary.

| Finding | Evidence | Signal risk | Fix | Confidence |
|---|---|---|---|---|
| 35% of leads have no click ID | 78 of 120 | those leads cannot match | capture click ID in the form hidden field and check the redirect path | high |
| Upload time used as conversion time | import file | wrong lag and credit | send the stage change time | high |
| Weekly cadence | schedule | model learns late | move to daily | medium |
| Primary role on a new import | action list | bidding on an unstable signal | set to secondary until stable | medium |

Match: 61 of 78 accepted = 78%. Decision: fix first. Approval needed: yes. Missing data: diagnostics reasons for the 17 rejected rows.

## Guardrails

- Do not make changes to live campaigns, pages, tags, containers, CRM fields or customer messages.
- Do not claim performance impact without evidence.
- Mark missing data clearly.
- Keep recommendations practical for a performance operator, founder or owner with a real advertising problem.
