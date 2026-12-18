# Adnui for Claude

Let Claude work on your Google Ads and Meta ads. This plugin connects Claude Code and Cowork to [Adnui](https://adnui.com)'s hosted MCP server. Claude can compare campaign performance, find spend without results and plan experiments. Where your Adnui workspace allows it, Claude can also draft campaigns and social posts. You approve every campaign change yourself, and new campaigns start paused.

This repository holds the plugin only. It contains no Adnui app code, credentials, API keys or secret headers.

## Install

You need an Adnui account with at least one connected ad account. Sign up at [adnui.com](https://adnui.com).

In a terminal, run:

```sh
claude plugin marketplace add Skillsail/adnui-agent-plugin
claude plugin install adnui@adnui
```

You can also add the marketplace and install the plugin from the `/plugin` menu in Claude Code. Then start Claude Code, run `/mcp`, select **adnui** and sign in. Your browser opens Adnui's sign-in page. Sign in and select **Connect agent**.

Cowork loads this plugin too. After installing it, connect Adnui under **Connectors**.

## Use it

Ask in your own words, for example "Why did my Meta costs go up last week?" The bundled `paid-media-review` skill shows Claude how to use Adnui's tools safely. Or start with a command:

| Command | What it does |
| --- | --- |
| `/adnui:weekly-review [account]` | Compares the last 7 complete days with the 7 days before. |
| `/adnui:spend-leaks [account] [days]` | Finds campaigns with spend but no conversions, or with a rising cost per conversion. |
| `/adnui:draft-ad [what to promote]` | Plans an ad and asks you to approve it. |

The weekly review and the spend check only read your reports.

## Server

- **URL:** `https://mcp.adnui.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth, handled by Claude

## Privacy

Claude sees only the ad accounts you connect in Adnui. You can disconnect Claude at any time under **Agents** in the Adnui app. Read the [privacy policy](https://adnui.com/legal/privacy) and the [terms](https://adnui.com/legal/terms).

## License

[MIT](LICENSE). The license covers the files in this repository, not the Adnui service.
