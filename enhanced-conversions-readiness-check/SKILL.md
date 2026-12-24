---
name: enhanced-conversions-readiness-check
description: Checks if Enhanced Conversions for Web or Leads are set up correctly. Use when GTM, GA4, Google Ads, Meta, consent, click ID or CRM import data must be checked before trusting reporting or changing bidding.
---

# Enhanced Conversions Readiness Check

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the user shares GTM, GA4, Google Ads, Meta Pixel/CAPI, consent, click ID, data layer or CRM import evidence tied to enhanced conversions readiness check.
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

1. Identify enhanced conversion type: web, leads or both, and the conversion action it supports.
2. Check available first-party fields, hashing, consent handling, user-provided data variable and tag implementation.
3. Review diagnostics, match quality, coverage and recent changes.
4. Flag missing fields, consent risk, wrong action mapping or low coverage.
5. Return readiness: ready, partial, not ready or needs technical validation.

## Decision rules

- If the data does not connect to revenue, pipeline, qualified leads or conversion quality, label the recommendation as a hypothesis.
- If platform metrics and downstream data disagree, trust the downstream source for business quality and platform data for delivery mechanics.
- If the issue could be tracking, offer, audience, page or follow-up, do not collapse it into one cause without evidence.
- Do not tell the user to edit live tags, containers, consent settings or conversion actions without an approval step.
- State the type first. Enhanced conversions for web and for leads need different inputs and different checks [platform guidance - verify current docs].
- Readiness is by field: which of email, phone, name and address reach the tag, in what format, and whether hashing happens in the tag or in your code.
- Consent comes before match rate. If the user did not consent, user data must not be sent.
- Read the platform diagnostics for the action, not only the setup screen. Setup can be green while few conversions carry data.
- Return one of: ready, partial, not ready, needs technical validation, with the one missing item.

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

Input: lead form conversion, enhanced conversions for leads. Form captures email, phone optional. Tag setup shows green. Diagnostics list a low share of conversions with user data. Form does not read consent state.

| Finding | Evidence | Signal risk | Fix | Confidence |
|---|---|---|---|---|
| Email is captured and normalized | form payload | fine | none | high |
| Phone is optional and often empty | form field | lower match coverage | accept, do not force the field | medium |
| Tag does not check consent | tag settings | compliance risk | gate user data on consent | high |

Readiness: partial. Decision: fix consent gating, then recheck diagnostics after one conversion window. Approval needed: yes. Missing data: diagnostics percentage and region mix.

## Guardrails

- Do not make changes to live campaigns, pages, tags, containers, CRM fields or customer messages.
- Do not claim performance impact without evidence.
- Mark missing data clearly.
- Keep recommendations practical for a performance operator, founder or owner with a real advertising problem.
