---
name: jotix
description: Manage the user's local jotix todos (Jira-linked tasks) via the globally installed `jotix` CLI - add, list, view, edit, complete, reopen, and remove todos. Use when the user explicitly asks to add/create a todo or ticket, mark something done, edit or reprioritize a task, or see their todo list. The user initiates all todo changes - never add, edit, or remove todos proactively.
---

# jotix CLI

A local todo list. Each todo has an id, title, priority (P1 highest, P3 lowest
and default), optional due date, optional Jira ticket, and done status.

Change todos only when the user asks, or when a skill they invoked says to.

## Commands

```sh
jotix list                      # open todos by priority, newest 30; --all, --done, --sort due, -l 50
jotix view 12                   # one todo with its comments
jotix add "Fix login redirect" -p 1 -d "friday" -t PVD-123
jotix edit 12 --title "New title" -p 2 -d "next monday" -t PVD-456
jotix done 12 15                # jotix undone 12 reopens
jotix remove 12
jotix comment add 12 "Waiting on Tyler's review"
jotix comment list 12           # comment ids, for: comment edit <comment-id> <body>, comment remove <comment-id>
```

`jotix <command> --help` lists every flag.

## Gotchas

- `-e`/`--editor` opens an interactive editor and hangs an agent shell. Use
  flags instead.
- The user names todos by title. Find the id with `jotix list --all`; if several
  match, show them and ask.
- `add` prints the new id: tell the user. Without `-d`, it takes a date phrase
  out of the title ("ship report by friday") and uses it as the due date.
- `edit` takes one id per call. `-d ""` or `-t ""` clears that field.
- `done` skips unknown ids with a warning and still exits 0, so read the output.
- `remove` is permanent and deletes the todo's comments; it prompts `[y/N]` when
  there are any. Prefer `done`, and confirm the todo unless the user gave its id.

## What to put in a comment

Comments give Esteban context for standups, reviews and handoffs that he could
not find elsewhere. Record blockers (who or what), decisions with their reasons,
cross-references, and what is left to do. Skip what the ticket, the code or the
todo's own timestamps already show; for a todo with a ticket, read the ticket's
comments first.

When a comment would help the team, or a finished todo's ticket has no comment
on the outcome, offer to add one to the ticket.
