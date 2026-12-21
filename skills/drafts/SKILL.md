---
name: drafts
description: List the campaigns, social posts and experiments saved in Adnui and show what each one needs next, such as an owner decision or a status check.
argument-hint: "[account or draft]"
disable-model-invocation: true
allowed-tools:
  - mcp__plugin_adnui_adnui__list_accounts
  - mcp__plugin_adnui_adnui__list_drafts
  - mcp__plugin_adnui_adnui__get_draft
  - mcp__plugin_adnui_adnui__list_google_search_campaigns
  - mcp__plugin_adnui_adnui__get_google_search_campaign
  - mcp__plugin_adnui_adnui__list_experiments
  - mcp__plugin_adnui_adnui__get_experiment
  - mcp__plugin_adnui_adnui__list_meta_drafts
  - mcp__plugin_adnui_adnui__get_meta_draft
---

Load the paid-media-review skill from this plugin before the first tool call, then follow it. Use the following account or draft selection.

$ARGUMENTS

1. Call `list_accounts`. Match the requested account. Cover every account when none is named.
2. List the saved items with the tools this connection offers. Use `list_drafts` in a combined workspace, `list_google_search_campaigns` and `list_experiments` in a standard workspace and `list_meta_drafts` in a Meta-only workspace. Use `list_network_drafts` only for a shared connection the user names. Stay on the first page unless older items are requested.
3. Group the items by what they need next: waiting for an owner decision, created and paused, active, rejected or dismissed, and uncertain. Leave out empty groups. Give the name, account, kind, status and saved date of each, and the revision when the result includes it. If the selection names one draft, open it with the matching get tool and show the complete saved plan and the latest receipt.
4. Name one next step for each group, such as requesting the owner's decision, checking a status or returning to the connection that saved the draft. A saved status alone does not establish delivery.

Read saved items only. Do not save, check a provider, request a decision or change anything.
