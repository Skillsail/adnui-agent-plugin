---
name: spend-leaks
description: Find Google Ads or Meta campaigns with spend and no conversions or rising cost per conversion through Adnui.
argument-hint: "[account] [days]"
disable-model-invocation: true
allowed-tools:
  - mcp__plugin_adnui_adnui__list_accounts
  - mcp__plugin_adnui_adnui__find_spend_leaks
---

Load the paid-media-review skill from this plugin before the first tool call, then follow it. Use the following scope and thresholds.

$ARGUMENTS

1. Call `list_accounts`. Match the requested accounts. If several are available and the scope is unclear, clarify first.
2. Use `find_spend_leaks` for each match with the identifiers required by this workspace. Default to seven complete days, 100 in account currency and a 25% increase unless the user specifies other thresholds. State the thresholds. If the tool is unavailable, explain the limitation.
3. Separate campaigns with zero conversions from campaigns whose cost per conversion rose. Show spend and change, keeping currencies separate. Explain missing data and suggest one reversible check for tracking, attribution lag or mix.

Read reports only. Do not pause, change or save anything.
