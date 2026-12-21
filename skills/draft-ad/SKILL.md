---
name: draft-ad
description: Save a Google Search or Facebook Feed campaign draft in Adnui and show the plan. Leave it pending unless the owner explicitly requests a decision.
argument-hint: "[what to promote]"
disable-model-invocation: true
---

Load the paid-media-review skill from this plugin before the first tool call, then follow it. Treat the following as the advertiser's brief.

$ARGUMENTS

1. Call `list_accounts`. Match the chosen account and available actions. Clarify the offer, landing page, country, currency, budget and any missing copy or image choice before saving.
2. Save one requested campaign with a unique request key. Use an average daily budget and maximum CPC for Search or a lifetime budget and schedule for Facebook Feed. If drafting is unavailable, explain the limitation and keep the plan in chat.
3. Read the saved draft and show the full plan. Leave it pending unless the user also asked for a decision. For requested creation, use `review_campaign` for a separate owner decision on that exact revision. Create paused and verify the receipt. Stop on dismissal, rejection or uncertainty. Never activate as part of drafting.
