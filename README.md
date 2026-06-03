# Morning Briefing — CEO Daily Brief in Under 3 Minutes

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/works_with-Claude_Code-orange)](https://claude.com/claude-code)
[![Strategy Sprints](https://img.shields.io/badge/built_by-Strategy_Sprints-red)](https://strategysprints.com)

**Most founders start their day reacting. This skill starts your day deciding.**

The Morning Briefing runs before you open email. It pulls yesterday's wins, today's calendar, overnight messages that matter, and your open loops — and presents them in a 2-minute read that gets you to first decision in under 3 minutes.

---

## What the brief covers

```
TODAY — [Day, Date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

YESTERDAY'S WINS
What closed, what moved, what shipped.

TODAY'S SCHEDULE  
Your calendar in order. Each meeting flagged: client, prospect, internal, or admin.

MESSAGES THAT MATTER
Overnight emails and messages filtered for action items only.
No FYI. No newsletters. Only things that need a decision.

OPEN LOOPS
Things you said you'd do that aren't done yet.
Ordered by age (oldest first) and importance.

TODAY'S ONE THING
The single most important thing to accomplish today.
Not a list. One thing.
```

---

## How to install

1. Install [Claude Code](https://claude.com/claude-code)
2. Connect Gmail and Google Calendar via MCP (see setup below)
3. Copy `SKILL.md` into `~/.claude/commands/morning-briefing.md`
4. Run `/morning-briefing` as the first thing every morning

---

## MCP Setup (Gmail + Google Calendar)

Add to your Claude Code MCP config (`~/.claude/mcp.json`):

```json
{
  "mcpServers": {
    "google-calendar": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-google-calendar"],
      "env": {
        "GOOGLE_CLIENT_ID": "your-client-id",
        "GOOGLE_CLIENT_SECRET": "your-client-secret",
        "GOOGLE_REFRESH_TOKEN": "your-refresh-token"
      }
    },
    "gmail": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-gmail"],
      "env": {
        "GOOGLE_CLIENT_ID": "your-client-id",
        "GOOGLE_CLIENT_SECRET": "your-client-secret",
        "GOOGLE_REFRESH_TOKEN": "your-refresh-token"
      }
    }
  }
}
```

Without integrations, run `/morning-briefing` and paste relevant context when prompted.

---

## The philosophy

The difference between a reactive day and a productive day is the first 3 minutes.

Reactive: open email → respond to whatever came in overnight → spend the day in other people's priorities.

Productive: read the brief → decide on today's one thing → work on that first → check email after.

This skill forces the productive version.

---

## Built by Strategy Sprints

The Morning Briefing is the first thing that runs inside the [Strategy Sprints](https://strategysprints.com) AI operation every day — surfacing what matters from overnight, setting the day's priority, and filtering everything else out.

Simon Severino teaches B2B founders to double revenue in 90 days by installing AI systems that give founders their time back.

**The Sales Show** — [youtube.com/@TheSalesShow](https://youtube.com/@TheSalesShow)  
**Work with Simon** — [strategysprints.com](https://strategysprints.com)

---

*MIT License. Free to use, fork, and adapt.*
