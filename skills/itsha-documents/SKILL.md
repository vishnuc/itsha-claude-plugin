---
name: itsha-documents
description: Create and edit documents and flowcharts in Itsha. Use when the user asks Itsha for an invoice, resume, cover letter, meeting agenda, minutes, timeline, seating plan or another document, wants a process drawn as a flowchart, or wants to change a document they already saved in Itsha.
---

Itsha has document makers (invoice, resume, agenda, minutes, timeline, seating plan and more) and an editable flowchart app. Use the Itsha connector's tools as follows.

## Create a document

For an invoice, resume, cover letter, flyer, QR code or trip plan, the shortcut tools `create_invoice`, `create_resume`, `create_cover_letter`, `create_flyer`, `make_qr_code` and `plan_trip` save it in one call; use the steps below for every other kind.

1. If you are not sure which maker fits, call `find_apps` with the request as `query`.
2. Call `document_schema` with the maker's `kind` to get its default document, field names, formats and limits.
3. Call `create_document` with `kind`, `name` and a `document` object holding only the fields the person gave you. It is merged onto the maker's defaults, so leave out what you do not know rather than inventing it. Pass `space_id` (from `list_spaces`) only if the person said which Space it should appear on; otherwise it is saved in their apps.

## Change a saved document

1. Find it: `list_documents` (optionally with `kind`), then `read_document` with its `tool_id`, or with the exact `kind` and `name`. The result includes the current `revision`.
2. Call `update_document` with that `revision` and a `patch` (a JSON merge patch: objects merge, arrays and plain values replace). `new_name` renames it.
3. An array in a patch replaces the whole array, so send every existing entry plus the new one. Connected apps cannot shorten an array or clear a text field; if the person wants something removed, say that it is done in Itsha itself.
4. If the call answers that the revision is out of date, read the document again and reapply the change.

## Draw a flowchart

Call `create_flowchart` with `title` and `mermaid`: Mermaid flowchart text starting with `flowchart TD` or `graph LR`, with nodes and labelled edges only (no subgraphs, no styling). For example:

```
flowchart TD
  A[Idea] --> B[Plan]
  B --> C[Build]
  C --> D{Review passed?}
  D -->|yes| E[Ship]
  D -->|no| B
```

Pass `space_id` to put it on an existing Space. Without it, Itsha makes a new Space named after the title, so say so in your reply.

## Limits to respect

- The tools create and change documents. They do not delete them, and they do not generate images.
- Keep names under 40 characters, and use the name and id the tool returns.
- If a write may have been sent twice, repeat it with the same `request_id` so it is applied once.

## Reply

Give the document's name and kind and the fields you filled in, then say that it can be opened and finished in Itsha. Do not paste the raw tool result.
