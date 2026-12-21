---
name: write-jira-tickets
description: This team's conventions for writing JIRA tickets — bugs and user stories — concise, with clear acceptance criteria, defaulting to the Paved project. Use when the user asks to write, draft, file, or create a JIRA ticket, bug report, or user story.
---

# Writing JIRA tickets

Draft the ticket in chat, wait for approval, then create it with the Atlassian
MCP tools: project `PVD` unless told otherwise, type `Bug` or `Story`.

Write just enough to remove ambiguity; when in doubt, be brief.

- **Description** carries the detail: implementation notes, affected areas,
  edge cases, API details, test expectations. Leave TDD out; it is implied for
  all coding work.
- **Acceptance criteria** are 3–4 broad, outcome-focused checks that say when
  the work is done.

## Bugs

Include a repro. If you don't know how to reproduce it, ask before writing. Add
environment or context (user, account, URL, timestamp) when it matters.

```md
**Steps to reproduce**
1. …
2. …

**Expected**: …
**Actual**: …

<Description>

**Acceptance criteria**
- [ ] The bug no longer reproduces in the primary scenario.
- [ ] The relevant boundary or failure behavior is handled.
- [ ] Existing behavior outside the fix remains unchanged.
```

## User stories

```md
As a <role>, I want <capability>, so that <outcome>.

<Description: the what and why, then the detail>

**Acceptance criteria**
- [ ] The capability works for the primary user scenario.
- [ ] The relevant boundary and failure behavior are handled.
- [ ] Existing behavior outside the requested scope remains unchanged.
```
