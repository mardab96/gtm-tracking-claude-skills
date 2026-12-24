---
name: consent-mode-impact-review
description: Evaluates consent setup and estimates signal loss impact. Use when GTM, GA4, Google Ads, Meta, consent, click ID or CRM import data must be checked before trusting reporting or changing bidding.
---

# Consent Mode Impact Review

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the user shares GTM, GA4, Google Ads, Meta Pixel/CAPI, consent, click ID, data layer or CRM import evidence tied to consent mode impact review.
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

1. Map CMP, consent defaults, consent updates, GTM consent checks and regional behavior.
2. Identify the implementation type and inspect the denied-default trace before
   calling a request a defect. Advanced consent mode can send cookieless pings
   while storage consent is denied; a defect is an absent or incorrect default,
   incorrect update, or traffic beyond intended consent behavior.
3. Compare consented vs modeled conversion signals, GA4 traffic, Google Ads conversions and geo/device patterns.
4. Flag blocked tags, late consent updates, missing denied defaults or overbroad firing.
5. Recommend consent-safe diagnostics and expected signal impact.

## Decision rules

- If the data does not connect to revenue, pipeline, qualified leads or conversion quality, label the recommendation as a hypothesis.
- If platform metrics and downstream data disagree, trust the downstream source for business quality and platform data for delivery mechanics.
- If the issue could be tracking, offer, audience, page or follow-up, do not collapse it into one cause without evidence.
- Do not tell the user to edit live tags, containers, consent settings or conversion actions without an approval step.
- Order of checks: denied defaults set before any tag loads, then the update call after the choice, then which tags are gated on which consent type. A late update is a different defect from a missing default.
- Name the consent types in play, including `ad_storage`, `analytics_storage`, `ad_user_data` and `ad_personalization`, and say which tag depends on which [platform guidance - verify current docs].
- Modeled conversions cannot be audited in the debug view. Describe their effect as direction and range, never as an exact recovered count.
- Compare by region: if only regions with a consent banner show the drop, consent is the likely cause. If all regions drop, look at tags first.
- Never advise bypassing or pre-ticking consent. Legal sign-off belongs to the owner.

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

Input: EU and US traffic, one CMP, GTM consent mode on. Preview shows ad tags firing 600 ms before the consent update on repeat visits. EU Google Ads conversions fell after the banner redesign. US did not.

| Finding | Evidence | Signal risk | Fix | Confidence |
|---|---|---|---|---|
| Update arrives after tags on repeat visits | GTM preview timeline | ad tags may fire under the wrong state | set denied defaults before load, send update on page load for returning users | medium |
| EU-only drop after the banner change | region split, US flat | consent acceptance fell, fewer measurable conversions | read modeled conversions as direction, do not backfill | medium |

Decision: fix the order, then monitor EU for one full conversion window. Approval needed: yes, CMP and GTM changes. Legal review goes to the owner. Missing data: banner acceptance rate before and after.

## Guardrails

- Do not make changes to live campaigns, pages, tags, containers, CRM fields or customer messages.
- Do not claim performance impact without evidence.
- Mark missing data clearly.
- Keep recommendations practical for a performance operator, founder or owner with a real advertising problem.
