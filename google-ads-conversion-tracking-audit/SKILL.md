---
name: google-ads-conversion-tracking-audit
description: Audits Google Ads conversion tracking setup: primary vs secondary actions, values, attribution, enhanced conversions, imports, duplicates and bidding signal quality. Use when GTM, GA4, Google Ads, Meta, consent, click ID or CRM import data must be checked before trusting reporting or changing bidding.
---

# Google Ads Conversion Tracking Audit

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the user shares GTM, GA4, Google Ads, Meta Pixel/CAPI, consent, click ID, data layer or CRM import evidence tied to google ads conversion tracking audit.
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

1. Inventory each Google Ads conversion action by source, status, primary/secondary role and include-in-conversions setting.
2. Check counting method, value source, attribution model, lookback window, enhanced conversions and offline import logic.
3. Compare Google Ads counts with GA4, CRM, backend and GTM debug traces for the same time window.
4. Flag duplicate actions, wrong optimization events, missing values, import lag, consent impact and low-confidence signals.
5. Return bidding readiness: safe to optimize, fix first, monitor, or ask for more data.

## Diagnostic rubric

Use this table when the user provides conversion action or tracking evidence:

| Conversion action | Source | Primary/Secondary | Count method | Value | EC/import status | Bidding risk |
|---|---|---|---|---|---|---|
| Action name | Website / GA4 / import / call / app | Current role | One / every / unknown | Static / dynamic / missing | Enhanced Conversions, import lag, match rate or missing-data marker | Safe / monitor / fix first / do not use for bidding |

Then call out:

- Optimization event: which action should drive bidding right now.
- Reporting mismatch: where Google Ads, GA4, CRM or backend disagree.
- Readiness gate: what must be fixed before budget or bidding changes.

## Decision rules

- If the data does not connect to revenue, pipeline, qualified leads or conversion quality, label the recommendation as a hypothesis.
- If platform metrics and downstream data disagree, trust the downstream source for business quality and platform data for delivery mechanics.
- If the issue could be tracking, offer, audience, page or follow-up, do not collapse it into one cause without evidence.
- Do not tell the user to edit live tags, containers, consent settings or conversion actions without an approval step.
- Optimization only on primary actions. Anything in "include in conversions" feeds bidding. List each action with its role before saying anything else.
- Counting method: "one" suits leads, "every" suits purchases. A lead action set to "every" counts repeat submits as new leads.
- Value: a fixed placeholder value is not revenue. Say whether values are dynamic, static or missing.
- Attribution model and window must match the decision. Do not recommend raising the window to hide a count gap.
- Bidding readiness is a verdict: safe to optimize, fix first, monitor, or ask for more data. Use the count-gap bands in `weekly-tracking-signal-readout`.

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

Input: 5 conversion actions. "Form submit" is primary, counting "every". "Thank-you view" is also primary and fires for the same lead. "Phone call" is secondary. Account is on Maximize Conversions.

| Finding | Evidence | Signal risk | Fix | Confidence |
|---|---|---|---|---|
| Two primary actions for one lead | action list | each lead counts about twice, bidding learns from inflated volume | demote "Thank-you view" to secondary | high |
| Lead action set to "every" | settings | repeat submits count | switch to "one" | high |

Readiness: fix first. Approval needed: yes, conversion setting changes affect bidding, so schedule outside a busy week. Missing data: CRM lead count for the same matured window.

## Guardrails

- Do not make changes to live campaigns, pages, tags, containers, CRM fields or customer messages.
- Do not claim performance impact without evidence.
- Mark missing data clearly.
- Keep recommendations practical for a performance operator, founder or owner with a real advertising problem.
