# FantasyBot Sports

FantasyBot Sports is an AI fantasy sports assistant for fantasy football,
basketball, baseball, and hockey. This plugin connects Claude to FantasyBot and
teaches it which FantasyBot tool answers each kind of fantasy question.

## What you can ask

With a league connected in the FantasyBot app (Sleeper, ESPN, Yahoo, CBS, and
other supported platforms), answers use your actual roster:

- "Who should I start this week?"
- "Who should I pick up off waivers in my league?"
- "Grade my team. What are my weaknesses?"
- "Will I win my matchup this week?"
- "Where do I rank in my league?"

With no league needed, ask about any player:

- "Should I start Jefferson or Chase this week?"
- "Is it a fair trade if I give Bijan Robinson for CeeDee Lamb?"
- "Top 20 fantasy wide receivers this week"
- "Compare Jokic and Wembanyama"

Supports the NFL, NBA, MLB, and NHL.

## What's in this plugin

- A skill that routes each fantasy question to the right FantasyBot tool.
- The address of the FantasyBot server, the same server as the FantasyBot
  Sports connector in the Claude directory.

## Getting started

Sign in with a free FantasyBot account when Claude asks you to connect. To get
answers about your own team, link your fantasy league once in the FantasyBot
app with the same account. Until then, the league tools explain how to link one
and the player tools work as normal.

## Limits

- FantasyBot reads leagues and never makes moves. It cannot set a lineup,
  submit a waiver claim, or propose a trade.
- All tools share one free daily usage limit per user. FantasyBot PRO raises it.
- Season-long fantasy only. No betting odds, sportsbook picks, or DFS lineups.

## Data

- The plugin's only connection is the FantasyBot server at
  `https://api.fantasybot.ai/claude/mcp`. The details of your fantasy questions,
  such as player names, the sport, and which league you mean, are sent there to
  produce the answer.
- You sign in with a FantasyBot account. FantasyBot stores your account email
  and the leagues you link, and uses them to answer questions about your team.
- The plugin runs no code on your computer. It contains one skill, which is a
  text guide for Claude, and the server address.
- The privacy policy linked below explains how data is handled and how to delete
  your account.

## Support

- Website: https://fantasybot.ai
- Support: https://fantasybot.ai/support
- Privacy policy: https://fantasybot.ai/privacy
- Terms of service: https://fantasybot.ai/terms

FantasyBot is a product of CardChain, Inc.

FantasyBot is an independent product, not affiliated with or endorsed by ESPN,
Yahoo, Sleeper, CBS, or any sports league. All marks belong to their owners.
