# Tally MCP server

Connection settings for the hosted MCP server of [Tally by koromo](https://tally.koromo.io/). Tally shows what your engineering team spends on GitHub Copilot, Cursor, Claude Code and the OpenAI API, and which seats nobody has used for 30 days.

This repository holds settings and docs only. The server is hosted and its source is not public.

## Connect

Endpoint: `https://tally.koromo.io/api/mcp` (Streamable HTTP)

**Claude Code**

```
claude mcp add --transport http tally https://tally.koromo.io/api/mcp
```

Then open `/mcp` and sign in.

**Other clients that read `mcpServers`**

```json
{
  "mcpServers": {
    "tally": {
      "type": "http",
      "url": "https://tally.koromo.io/api/mcp"
    }
  }
}
```

If your client has no OAuth sign-in, issue an agent key at https://tally.koromo.io/rate-limits#agent and send it as `Authorization: Bearer <key>`.

Tally is also in the Claude directory as "Tally by Koromo".

## What you can ask

- "Which Copilot and Cursor seats has nobody used in the last 30 days, and what do they cost a month?"
- "How much has each team spent this month against its budget?"
- "Which of my Claude accounts still has room before its limit?"

## Main tools

| Tool | What it does |
| --- | --- |
| `get_summary` | Read the spend summary |
| `get_reclaim` | Read seats to reclaim |
| `get_report` | Read a monthly report |
| `get_budgets` | Read budgets and keys |
| `get_connections` | Read data connections |
| `get_rate_limits` | Read AI account usage |
| `list_my_claude_accounts` | Pick a Claude account with room left |
| `save_budget_cap` | Set a team's budget cap |

Tools that issue or revoke keys do not appear when you connect with OAuth. All tools and their inputs: https://tally.koromo.io/developers

## Before you start

- You need a Tally account. 14-day free trial without a card, then from $99 a month
- Copilot needs a Business or Enterprise plan. Cursor needs Enterprise
- Tally never removes a seat itself. An admin does that in each tool
- New sign-ups from the EU, the UK and mainland China are not available yet

Questions: https://tally.koromo.io/contact
