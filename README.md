# Adnui for Claude

Compare Google Ads and Meta results, find campaigns that spent money without a conversion and draft changes with [Adnui](https://adnui.com/mcp). Use Claude Code or Cowork to prepare Google Search campaigns and review the exact keywords, ad copy, destination and budget. In invited workspaces you can also prepare Facebook Feed campaigns, Facebook Page posts, Instagram photos and Threads updates.

For Facebook Feed, choose an existing image from your Meta ad account. For Instagram, supply a caption and a public HTTPS link to a JPEG you have permission to publish. Facebook Page and Threads drafts use text. The Claude connector does not generate images, audio or video.

You need an Adnui account, a plan that covers your ad accounts and permission to use them. Google Ads reporting and Search require limited beta access. Meta campaign creation, publishing and combined workspaces require an invitation. Use a Claude workspace with data controls that meet [Adnui’s terms](https://adnui.com/legal/terms). The connected workspace, your permissions and the approval features of your client determine which actions are available.

## Install and connect

1. Sign in to [Adnui](https://app.adnui.com) and connect the accounts you want to use under **Ad accounts**. Threads requires its own login.
2. Once this version is available in the public repository, add the marketplace in Claude Code and install the plugin. You can also use the `/plugin` menu.

   ```sh
   claude plugin marketplace add Skillsail/adnui-agent-plugin
   claude plugin install adnui@adnui
   ```

3. In Claude Code, open `/mcp`, select **plugin:adnui:adnui** and authenticate. In Cowork, install the plugin and connect Adnui under **Connectors**. Review the workspace and permissions in Adnui before choosing **Connect agent**. Keep passwords and verification codes in the sign-in flow.

For a custom Claude connector, use `https://mcp.adnui.com/claude/mcp` and choose OAuth. If you previously used another server URL, authorize the new connection separately. You may still see shared Google Search drafts and experiments. Keep using the original connection for pending decisions.

To get a newer version later, run `claude plugin marketplace update adnui` and `claude plugin update adnui@adnui`, then restart Claude Code.

## Try it

- “Compare last week's Google Ads and Meta results with the previous seven days. Keep each currency separate.”
- “Which campaigns spent at least €100 with no attributed conversions in the past seven complete days?”
- “Draft a Google Search ad for my print shop. Ask me for the budget and keywords. Leave it in Adnui.”
- “Show me the images I can use for a Facebook Feed campaign and the Page it would run from.”
- “Save a Facebook Page draft announcing our Saturday opening. Leave it unpublished.”
- “Which saved drafts are still waiting for my decision?”

| Command | Result |
| --- | --- |
| `/adnui:weekly-review [account]` | Compares two seven-day periods. |
| `/adnui:spend-leaks [account] [days]` | Flags spend without conversions and rising cost per conversion. |
| `/adnui:draft-ad [brief]` | Saves a campaign draft for inspection. |
| `/adnui:drafts [account or draft]` | Lists saved drafts and what each one needs next. |

`weekly-review`, `spend-leaks` and `drafts` only read. In Claude Code they use their read-only Adnui tools without a permission prompt. Saving a draft and requesting a decision still ask first. In a standard workspace, you can also save a proposed experiment with a success measure and stopping rule. An experiment decision changes only the record in Adnui.

## What happens when you approve

Saving a draft leaves your advertising accounts unchanged. Check the full plan before making a decision. Campaigns start paused. Creation, activation and pausing each require a separate owner decision on the original connection. Activation can lead to ad charges from Google or Meta. Google Search daily spend can vary. Adnui sets no end date or total cap for Search. Verify the resulting status and check delivery in the ad platform.

Google and Meta changes need an approved confidential client and an interactive owner form. Standalone Cowork does not provide these forms. Claude Code uses its own OAuth client. Where either requirement is unmet, reports and saved plans remain available within your permissions. No approval link is issued. Publishing can make a post public immediately. Editing or deleting a supported Facebook Page post requires another decision. If a form is dismissed or a result is uncertain, check the saved draft and current provider status before taking any further action.

## Connection and privacy

The plugin adds skills and one hosted MCP server at `https://mcp.adnui.com/claude/mcp` over Streamable HTTP with OAuth. It runs no local server, scripts or hooks and requires no API key. Claude sends tool arguments such as account identifiers, date ranges, ad copy, media references and budgets to Adnui. Adnui returns authorized reports, draft details and decision receipts to Claude. Adnui uses your connected platforms to retrieve data and carry out approved changes. A status check updates the saved receipt. If you ask to send feedback and confirm the exact message in the native form, Adnui shares it with its support team along with your verified account email for replies.

Review [data handling](https://adnui.com/legal/privacy), [deletion instructions](https://adnui.com/legal/data-deletion) and [terms](https://adnui.com/legal/terms). Revoke Claude access under **Agents** in Adnui. Disconnecting an agent does not stop running ads or remove published content.

## Troubleshooting

If no accounts appear, check the selected workspace and account connections in Adnui. If an action is missing, check the account's permissions and whether your client can show the required review. A draft belongs to the connection that saved it. Return to that connection before requesting a decision. For sign-in errors, restart authentication from the client. See the [documentation](https://adnui.com/docs) or [contact support](https://adnui.com/contact) without including tokens or customer records. To report a security concern, email [hello@adnui.com](mailto:hello@adnui.com).

## License

The [MIT license](LICENSE) covers this plugin. The hosted service has its own terms.
