# Global rules

These apply in every repo. A repo's own `AGENTS.md`, `CLAUDE.md`, `.agents/skills/` and `docs/` outrank them.

## Repo conventions

Before writing code, find how the repo already solves the same problem and match its idiom, naming and file layout. Use the repo's own tooling for lint and tests (`mise run ...`, Docker, package scripts). Run the tests your change affects; CI runs the full suite.

Where a skill says `GLOSSARY.md`, use the glossary the repo already has: `docs/domain/glossary.md` in most Paved repos, `CONTEXT.md` in some personal ones.

## Esteban decides

Each approval covers only the instance he approved:

- **Pushing a branch or opening a PR**: wait until he asks.
- **PR and Jira comments or replies**: show the exact text in chat and wait. Approval to make a change does not cover replying about it.
- **Merging a PR**: he does it himself, even after saying it is ready.
- **Deploys and infrastructure changes**: give him the exact command in chat to run.
- **Breaking changes**: ask first.
- **Incidental problems** (a rotted test, a vacuous assertion, a masked bug): fix in a commit holding only that change, then stop, report it and wait for his answer.

## Git and Jira

- Name ticket branches `<lowercase-key>-<slug>` (`pvd-2145-resolve-send-inputs`), cut from the freshly fetched default branch. Only a stacked PR branches from its parent.
- Read and change Jira through the Atlassian MCP tools (cloudId `paved.atlassian.net`); the `jira` CLI has no token in agent shells. `getJiraIssue` omits comments unless `fields` includes `comment`.

## Code comments

Write a comment only for what names, types, structure and tests cannot say: an external constraint, a non-obvious ordering or safety requirement, a deliberate omission, or a workaround with its removal condition. Keep it to one or two lines, in the one place a maintainer would look.

Comments state what is true now. History, review discussion, ticket IDs and verification records go in the commit message or PR; vendor behavior stays in vendor docs. After applying review feedback, re-read the whole file and remove comments the change made stale.
