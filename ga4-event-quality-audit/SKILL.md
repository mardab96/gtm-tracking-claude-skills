---
name: ga4-event-quality-audit
description: Checks event naming, parameters, key events and reporting logic. Use when GTM, GA4, Google Ads, Meta, consent, click ID or CRM import data must be checked before trusting reporting or changing bidding.
---

# GA4 Event Quality Audit

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the user shares GTM, GA4, Google Ads, Meta Pixel/CAPI, consent, click ID, data layer or CRM import evidence tied to ga4 event quality audit.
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

1. List GA4 events, key events, parameters, user properties and naming conventions.
2. Check whether event names are consistent, business-readable and mapped to reporting needs.
3. Validate required parameters: value, currency, item data, form_id, lead_type, transaction_id or content group as relevant.
4. Compare GA4 counts with platform, backend or CRM counts for the same window.
5. Recommend event cleanup, parameter fixes or reporting changes with confidence.

## Decision rules

- If the data does not connect to revenue, pipeline, qualified leads or conversion quality, label the recommendation as a hypothesis.
- If platform metrics and downstream data disagree, trust the downstream source for business quality and platform data for delivery mechanics.
- If the issue could be tracking, offer, audience, page or follow-up, do not collapse it into one cause without evidence.
- Do not tell the user to edit live tags, containers, consent settings or conversion actions without an approval step.
- Names first: one convention (snake_case, verbs for actions), one name per action. Two names for one action split the data.
- A key event must map to a business action someone owns. If nobody reads it, mark it as noise, not as a key event.
- Required parameters per event type: purchase needs `value`, `currency`, `transaction_id`. Lead events need a form or lead type. Missing currency makes value unusable.
- Compare against backend with the count-gap bands in `weekly-tracking-signal-readout` on matured days.
- Do not delete or rename events in a live property without an approval step. History does not rename.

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

Input: GA4 export. Events `form_submit`, `formSubmit` and `lead` all fire from the same contact form. Only `lead` is marked as a key event. `purchase` events lack `currency` on 100% of hits.

| Finding | Evidence | Signal risk | Fix | Confidence |
|---|---|---|---|---|
| Three names for one action | event list | counts split, reports disagree | pick one, retire the others in GTM | high |
| purchase lacks currency | event parameter report | value cannot be summed across currencies | add `currency` to the tag | high |
| Key event covers only one of three names | key event list | undercounts leads | consolidate before reading trends | medium |

Decision: fix in GTM, test in preview. Approval needed: yes. Missing data: backend lead count for the same matured window.

## Guardrails

- Do not make changes to live campaigns, pages, tags, containers, CRM fields or customer messages.
- Do not claim performance impact without evidence.
- Mark missing data clearly.
- Keep recommendations practical for a performance operator, founder or owner with a real advertising problem.
