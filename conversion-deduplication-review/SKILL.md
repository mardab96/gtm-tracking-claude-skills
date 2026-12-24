---
name: conversion-deduplication-review
description: Verifies deduplication logic for Google Ads and Meta. Use when GTM, GA4, Google Ads, Meta, consent, click ID or CRM import data must be checked before trusting reporting or changing bidding.
---

# Conversion Deduplication Review

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the user shares GTM, GA4, Google Ads, Meta Pixel/CAPI, consent, click ID, data layer or CRM import evidence tied to conversion deduplication review.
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

1. Identify which platforms need deduplication and which key they use: event_id, transaction_id, order_id or click ID.
2. Check whether browser and server events share the same deduplication key and timing window.
3. Compare deduplication diagnostics, duplicate warnings and event count differences.
4. Flag mismatched IDs, regenerated IDs, delayed server events and parallel integrations.
5. Recommend deduplication fixes only after a reproducible debug trace.

## Decision rules

- If the data does not connect to revenue, pipeline, qualified leads or conversion quality, label the recommendation as a hypothesis.
- If platform metrics and downstream data disagree, trust the downstream source for business quality and platform data for delivery mechanics.
- If the issue could be tracking, offer, audience, page or follow-up, do not collapse it into one cause without evidence.
- Do not tell the user to edit live tags, containers, consent settings or conversion actions without an approval step.
- Name the key per platform. Meta browser and server events dedupe on matching `event_name` and `event_id` [platform guidance - verify the current window in docs]. Google Ads dedupes on `transaction_id` for purchase style actions. A shared key must be identical in both paths, not regenerated.
- Do not ask for a fix until you have one reproducible trace: one real test order showing browser and server events with their IDs side by side.
- Two integrations for one platform (plugin plus manual tag) are a duplicate source until proven otherwise.
- Do not tell the user to delete one path. Server events often cover users the browser path loses, so recommend aligning keys.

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

Input: test order #T-1042. Browser Pixel purchase: event_id `ord_1042`. Server CAPI purchase: event_id `1042-1738`. Meta purchases are above backend orders. Google Ads uses `transaction_id` = `1042`.

| Finding | Evidence | Signal risk | Fix | Confidence |
|---|---|---|---|---|
| Browser and server event_id differ | trace above | Meta counts both | send the same event_id from the data layer to both paths | high |
| Google Ads transaction_id stable | trace | low | none | high |

Decision: fix, with a retest on 3 fresh orders. Approval needed: yes, tag and server edits. Missing data: Meta deduplication diagnostics for the last 7 matured days.

## Guardrails

- Do not make changes to live campaigns, pages, tags, containers, CRM fields or customer messages.
- Do not claim performance impact without evidence.
- Mark missing data clearly.
- Keep recommendations practical for a performance operator, founder or owner with a real advertising problem.
