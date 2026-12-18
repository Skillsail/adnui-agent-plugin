---
name: weekly-review
description: Compare the last 7 complete days of ad performance with the 7 days before, through Adnui.
argument-hint: "[account]"
disable-model-invocation: true
allowed-tools: mcp__plugin_adnui_adnui__list_accounts, mcp__plugin_adnui_adnui__campaign_performance
---

Review my ads with Adnui. Follow the paid-media-review skill from this plugin. Account: $ARGUMENTS

1. Call `list_accounts`. Use the account named above, or every available live account if none is named. If no account is available, say so and point me to Ad accounts in the Adnui app.
2. For each account, call `campaign_performance` with `days` set to 7. It compares the last 7 complete days with the 7 days before.
3. Lead with what changed in spend and attributed conversions. Then explain the biggest drivers and any offsetting gains, what the data cannot tell us, and one next step.

Keep currencies and conversion types separate. Do not save, draft or change anything.
