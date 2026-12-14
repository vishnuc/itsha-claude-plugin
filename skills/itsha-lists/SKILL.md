---
name: itsha-lists
description: Read and update the person's Itsha lists, reminders, planners, trackers and notes. Use when the user asks what is on an Itsha list, wants to add, tick off or change an item, log a tracker entry, write a note, or make a new list in Itsha.
---

Itsha keeps a person's apps (to-do lists, grocery lists, reminders, planners, trackers, notes, timers) in Spaces. Use the Itsha connector's tools as follows.

## Find the app

1. If the person names an app ("my grocery list", "Weekend chores"), call `read_app` with `name`. The match is fuzzy and not case-sensitive.
2. If the result's status is `choose`, show the names it offers, ask which one, then call again with that `tool_id`.
3. For an overview, call `list_spaces` and `list_tools`. To read rows across several apps at once, call `list_items` with `kind` (`todo`, `grocery`, `reminder`, `planner`, `tracker`, `note`, `timer` or `all`) and, for lists, `filter` (`open`, `done` or `all`). While `has_more` is true, call again with the returned `next_cursor` and the same other arguments.

Once you have a `tool_id`, use it for every later call on that app. Otherwise pass `kind` and the exact `name`.

## Add rows

Call `add_items` with the target and `items`, one object per row:

- A task: `{ "text": "Call the dentist" }`. Subtasks go in `children`, each with `text`.
- A grocery item: add `qty`, for example `{ "text": "Milk", "qty": "2" }`.
- A reminder: add `at` as an ISO timestamp with the person's UTC offset. Work out "tomorrow at 9" yourself before calling.
- A tracker entry: put the amount in `value`, in the tracker's own unit. Read the tracker first: a Water tracker counts ml, so two 250 ml glasses is `value: 500`.
- A note page: put the whole page in `text` and keep the person's wording.

Set `create_if_missing: true` (with `kind` and `name`) only when the person asked for a list that may not exist yet.

## Tick off, reopen, change

- Tick off: `complete_items` with `match` set to the row's text or id. `completed: false` reopens it.
- Change a row that already exists: `update_item` with `match` and the new `text`, `at` or `value`, or a `fields` object such as `{ "qty": "3" }`, `{ "priority": 3 }` (3 high, 1 low) or `{ "append": "one more line" }` for a note. Do not add a second row when the person is correcting one.
- For fields you do not know, call `tool_schema` with the `kind`.

## Make a new list

Call `create_tool` with `kind`, `name` and, when the person listed rows, `items`. Pass `space_id` from `list_spaces` only if they said which Space it belongs on. Do not ask for rows before creating an empty list.

## Limits to respect

- To delete, use `remove_items` for rows, `remove_tool` for a whole saved app, `remove_panel` to take an app off a Space and `remove_space` for a Space. Name exactly what will go and ask first: a removal is permanent.
- A note can be added to with `fields.append`; do not try to rewrite or shorten one.
- Vault items are encrypted and are never returned. Do not ask the person for passwords or other secrets.
- If a read answers `result_too_large`, ask again with a lower `limit` or a narrower `kind` or `filter`.
- If a write may have been sent twice (a timeout, a retry), repeat it with the same `request_id` so it is applied once.

## Reply

Say which app you read or changed and what changed, in a sentence or a short list. Use the app's name as Itsha shows it. Do not paste the raw tool result.
