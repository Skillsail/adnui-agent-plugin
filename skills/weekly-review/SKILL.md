---
name: weekly-review
description: Compare the last seven complete days of Google Ads or Meta performance with the previous seven through Adnui.
argument-hint: "[account]"
disable-model-invocation: true
allowed-tools:
  - mcp__plugin_adnui_adnui__list_accounts
  - mcp__plugin_adnui_adnui__campaign_performance
---

Load the paid-media-review skill from this plugin before the first tool call, then follow it. Use the following account selection.

$ARGUMENTS

1. Call `list_accounts`. Match the requested accounts. If several are available and the scope is unclear, ask which to review.
2. For each match, use `campaign_performance` with `days` set to 7 and the identifiers required by the selected workspace. Compare the last seven complete days with the seven before them.
3. Lead with changes in spend and attributed conversions. Explain the largest drivers and offsets, uncertainty and one useful next step. Keep currencies, reach and attribution separate.

Read reports only. Do not save drafts or request changes.
