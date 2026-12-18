---
name: draft-ad
description: Plan a new Google Search or Meta ad through Adnui and send it to the owner for approval. Nothing goes live without the owner's decision.
argument-hint: "[what to promote]"
disable-model-invocation: true
allowed-tools: mcp__plugin_adnui_adnui__list_accounts
---

Plan a new ad with Adnui and ask me to approve it. Follow the paid-media-review skill from this plugin. What to promote: $ARGUMENTS

1. Call `list_accounts` to see which accounts and actions this connection supports.
2. If it can draft campaigns or posts, ask only for what is missing to complete the plan, at most two questions at a time: the offer and landing page, the goal, the account, the audience or country, and the budget.
3. Save the complete plan with the matching draft tool and a unique request key. Show me the saved plan in full, then request my decision with `review_campaign` in the same turn.
4. If this connection cannot draft campaigns or posts, say so. Offer a measured experiment instead, and save it with `draft_experiment` only if I ask.

New campaigns are created paused. Never approve for me, treat a chat message as approval or retry a dismissed decision.
