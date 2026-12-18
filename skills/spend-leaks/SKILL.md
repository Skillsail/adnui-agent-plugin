---
name: spend-leaks
description: Find Google Ads or Meta campaigns that spend without conversions, or whose cost per conversion is rising, through Adnui.
argument-hint: "[account] [days]"
disable-model-invocation: true
allowed-tools: mcp__plugin_adnui_adnui__list_accounts, mcp__plugin_adnui_adnui__find_spend_leaks
---

Find where my ad spend is not paying off. Follow the paid-media-review skill from this plugin. Request: $ARGUMENTS

1. Call `list_accounts`. Use the account named above, or every available live account if none is named. If no account is available, say so and point me to Ad accounts in the Adnui app.
2. For each account, call `find_spend_leaks`. Use the number of complete days named above, or the tool's default of 7. Keep the default thresholds unless I gave others, and say which ones you used.
3. List campaigns with zero conversions separately from campaigns whose cost per conversion rose. Give the spend and the change for each.
4. Suggest one reversible check or experiment for the largest item. A flag is not proof of waste: tracking, attribution lag and mix can explain it.

Do not pause, change or save anything.
