# Itsha Workspace

Work with your Itsha Spaces and apps from a conversation with Claude.

Itsha is a life workspace: Spaces (boards) that hold your apps, such as to-do lists, grocery lists, reminders, planners, trackers, notes, timers, documents and flowcharts. This plugin connects Claude to your Itsha account and adds two skills that teach Claude how to use it well.

## Install

In Claude, open Customize, then Plugins, find Itsha Workspace and add it. Open the plugin's Connectors tab, connect Itsha and sign in with your Itsha account.

In Claude Code:

```
/plugin install itsha-workspace --marketplace vishnuc/itsha-claude-plugin
```

Then run `/mcp`, choose itsha and sign in with your Itsha account.

## What you can ask for

- "What is left on my grocery list?"
- "Add 'call the dentist' to my Weekend chores list."
- "Mark 'Water the plants' as done."
- "Log 500 ml of water."
- "Make a packing checklist for Bali with passport, sunscreen and a raincoat."
- "Make an invoice for Acme: 3 hours of design work."
- "Draw idea, plan, build, review as a flowchart in Itsha."

## What is in the plugin

- **The Itsha connector** (`.mcp.json`): the Itsha MCP server at `https://itsha.com/mcp`. You sign in with your Itsha account and press Allow. No API key is used.
- **itsha-lists** (skill): reading lists, reminders, planners, trackers and notes; adding rows, ticking them off and changing them; making a new list.
- **itsha-documents** (skill): creating and editing documents such as invoices, resumes and agendas, and drawing flowcharts.

The plugin has no scripts, hooks or local programs. It is Markdown and JSON only.

## What Claude can and cannot do

Claude can read your Spaces, your apps and their rows, add rows, tick them off, change them, and create new Spaces, apps, documents and flowcharts.

Claude cannot delete your Spaces, apps, rows, pages or documents: deleting is done in Itsha itself. Claude cannot read your Vault; Vault items stay encrypted.

## Data

When Claude calls an Itsha tool, the arguments for that call (for example the list name and the text of a new task) are sent to your Itsha account at `itsha.com`, and Claude receives what the tool returns. The plugin sends nothing anywhere else and stores nothing itself. Itsha's privacy policy is at https://itsha.com/legal/privacy.

You can see and disconnect connected apps in Itsha under Menu, MCP, Connected apps. Disconnecting leaves your saved data in place.

## Before you start

A free Itsha account is all you need; Itsha Plus adds more Spaces and apps.

## Help

Setup guide: https://itsha.com/mcp/docs. Support: https://itsha.com/support.

Itsha's app code is open source (AGPL-3.0) at https://github.com/vishnuc/itsha. This plugin is MIT, published by VWEB TECHNOLOGIES LLP, which operates Itsha.
