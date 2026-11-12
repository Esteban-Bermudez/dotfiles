---
name: jotix
description: Manage the user's local jotix todos (Jira-linked tasks) via the globally installed `jotix` CLI - add, list, view, edit, complete, reopen, and remove todos. Use when the user explicitly asks to add/create a todo or ticket, mark something done, edit or reprioritize a task, or see their todo list. The user initiates all todo changes - never add, edit, or remove todos proactively.
---

# jotix CLI

`jotix` is on PATH (installed at `~/.local/bin/jotix`). It manages a local SQLite todo list. Every todo has: id, title, priority (P1 highest → P3 lowest, default 3), optional due date, optional Jira ticket, done status.

**Rules:**
- Only act when the user explicitly asks. Never create, edit, complete, or remove todos on your own initiative.
- Never use `-e`/`--editor` flags — they open an interactive `$EDITOR` session and will hang.
- `remove` is permanent (no undo). Confirm the target by id/title before removing unless the user gave the exact id.
- `add` prints the new todo's ID — capture it and tell the user.

## Commands

### Add
```sh
jotix add "Fix login redirect" -p 1 -d "friday" -t PAV-123
```
- `-p, --priority` 1–3 (1 = highest; defaults to 3)
- `-d, --due` natural language via chrono-node: `tomorrow`, `friday at 9am`, `2026-07-10`
- `-t, --ticket` Jira ticket key
- Without `-d`, a date phrase inside the title is auto-extracted and stripped from the title (e.g. `jotix add "ship report by friday"`). Quote the whole title.

### List (alias: `ls`)
```sh
jotix list                      # incomplete todos, sorted by priority, newest 30
jotix list --all                # completed + incomplete
jotix list --done               # completed only
jotix list --sort due           # sort: priority | created | updated | due
jotix list -r                   # reverse sort
jotix list -l 50                # limit (applied from the newest end)
```
`--all`, `--done`, `--todo` are mutually exclusive. Default is `--todo`.

### View
```sh
jotix view 12 15                # detail card per id; accepts multiple ids
```
Comments on the todo are shown inline below the card (single-todo only).
Created/Updated timestamps are human-readable (e.g. `Jul 7, 2026 at 7:03 PM`).

### Edit (aliases: `change`, `update`)
```sh
jotix edit 12 --title "New title" -p 2 -d "next monday" -t PAV-456
jotix edit 12 --status done     # or: --status todo
jotix edit 12 -d "" -t ""       # empty string clears due date / ticket
```
Exactly **one** id per invocation; at least one flag required. To edit several todos, run `edit` once per id.

### Done / Undone
```sh
jotix done 12 15 18             # aliases: check, complete, finish, close
jotix undone 12                 # aliases: uncheck, incomplete, reopen
```
Both accept multiple ids; unknown ids are skipped with a warning (exit code stays 0 — read the output).

### Remove (aliases: `rm`, `delete`, `del`)
```sh
jotix remove 12 15
```
Permanent deletion. Prefer `done` unless the user clearly wants the todo gone.

If a todo has comments, you'll be prompted `[y/N]` to confirm before deletion.
Comments are cascade-deleted automatically.

### Comment (aliases: none — subcommand group)
```sh
jotix comment add <todo-id> <body>       # add a comment (free-form text)
jotix comment list <todo-id>             # list comments with their ids, bodies, timestamps
jotix comment edit <comment-id> <body>   # edit an existing comment's body
jotix comment rm <comment-id>            # delete a comment by id
```
Comments have their own `id`. Use `jotix comment list <todo-id>` to see them.
They're also shown inline in `jotix view <id>`. Each comment stores
`created_at` and `updated_at` timestamps.

`jotix view <id> -e` opens the todo AND its comments in `$EDITOR`.
Comment bodies can be edited inline there, or cleared to delete them.

### Commenting guidance (when to comment)

**The rule: comment only what is NOT already captured in the code, the
linked ticket, or the todo itself.** Comments exist to give future-you
(standup, performance review, handoff) context that is not discoverable
elsewhere. When in doubt, check before commenting.

Skip the comment when the info already lives somewhere:
- **In the ticket** — e.g. a PR link or status already posted on the ticket.
  Don't mirror "opened PR #X" into jotix if the ticket tracks it.
- **In the code / commits** — implementation details, what was changed,
  how it works.
- **In jotix itself** — created/updated/done timestamps already record
  when work happened.

Do comment when it is NOT elsewhere and it matters later:
- **Blockers** — waiting on a person, a decision, a dependency, a review,
  an environment. Always record who/what you're blocked on.
- **Decisions & rationale** — why you went a direction, tradeoffs weighed,
  options rejected and why.
- **Cross-references** — e.g. "PR #43 has the full implementation ready
  if we revisit", "awaiting manager's decision on the PR".
- **Outstanding / follow-ups** — what's left and what would unblock it
  (e.g. traffic thresholds, stable patterns).

Ticket linkage:
- If the todo has a ticket (`-t KEY`), check the ticket before commenting —
  fetch it (`jira issue view KEY --plain`, see the `jira` skill) and read
  its comments. Don't duplicate what's already on the ticket.
- If a jotix comment is worth the team seeing, prompt the user to mirror it
  onto the ticket (offer to add it via the `jira` skill) — don't post to
  the ticket unprompted.
- When completing a todo that has a ticket, if the ticket has no comment
  capturing the outcome/decision, remind the user and offer to add one.

## Finding ids

Users refer to todos by title, not id. Run `jotix list --all` (or plain `jotix list`), match the title in the output (id is the first column), then act on the id. If the match is ambiguous, show the candidates and ask.
