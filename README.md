# Itsha Workspace

Work with your Itsha Spaces and apps from a conversation with Claude.

Itsha is a life workspace: Spaces (boards) that hold your apps, such as to-do lists, grocery lists, reminders, planners, trackers, notes, timers, documents and flowcharts. This plugin connects Claude to your Itsha account and adds two skills that teach Claude how to use it well.

## Getting started

In Claude, open Customize, then Plugins, find Itsha Workspace and add it. Open the plugin's Connectors tab, connect Itsha and sign in with your Itsha account.

## What you can ask for

- "What is left on my grocery list?"
- "Add 'call the dentist' to my Weekend chores list."
- "Mark 'Water the plants' as done."
- "Log 500 ml of water."
- "Make a packing checklist for Bali with passport, sunscreen and a raincoat."
- "Make an invoice for Acme: 3 hours of design work."
- "Draw idea, plan, build, review as a flowchart in Itsha."

## What is in the plugin

- **The Itsha connector**: you sign in with your Itsha account and press Allow.
- **itsha-lists** (skill): reading lists, reminders, planners, trackers and notes; adding rows, ticking them off and changing them; making a new list.
- **itsha-documents** (skill): creating and editing documents such as invoices, resumes and agendas, and drawing flowcharts.

The plugin is Markdown and JSON only.

## What Claude can and cannot do

Claude can read your Spaces, your apps and their rows, add rows, tick them off, change them, and create new Spaces, apps, documents and flowcharts.

Claude can also plan posts on Itsha's Social Media Scheduler and Content Scheduler (you approve each network or website in Itsha before anything is published), and check on and send instructions to coding sessions on computers you have linked to Itsha, in projects you trusted. Stopping a session or answering its approval prompt needs your confirmation.

Claude can remove rows, panels, apps, templates, flowcharts and Spaces you own; it asks before every change, and a removal is permanent. Claude cannot read your Vault; Vault items stay encrypted.

What the tools can change, in plain words: they add, edit and permanently delete your own Itsha data (rows, apps, templates, flowcharts and Spaces); they publish posts to websites you have approved in Itsha and add social posts to your calendar; and they send text to, interrupt or end coding sessions on computers you have linked to Itsha. They cannot make payments or change who can access your account.

## Data

When Claude calls an Itsha tool, the arguments for that call (for example the list name and the text of a new task) are sent to your Itsha account, and Claude receives what the tool returns. The plugin sends nothing anywhere else and stores nothing itself. Itsha's privacy policy is linked from this plugin's listing.

You can see and disconnect connected apps in Itsha under Menu, MCP, Connected apps. Disconnecting leaves your saved data in place.

## Before you start

A free Itsha account is all you need; Itsha Plus adds more Spaces and apps.

## Help

The setup guide and support are on the Itsha website.

Itsha's app code is open source (AGPL-3.0). This plugin is MIT, published by VWEB TECHNOLOGIES LLP, which operates Itsha.
