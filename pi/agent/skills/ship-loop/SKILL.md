---
name: ship-loop
description: Esteban's end-to-end ticket loop - Jira and jotix setup, a worktree, Opus worker subagents writing test-first, PAVEL and ponytail reviews until clean, then rebased PRs and a status report. Use when Esteban asks to implement a ticket end to end, to "follow the loop", or for "TDD, DRY, YAGNI, PAVEL and ponytail until clean, then PRs".
---

# Ship loop

Asking for this loop is Esteban's go-ahead to move the ticket, update its jotix todo, run subagents, commit, push and open PRs; the "wait for the user" steps in the skills below are already satisfied. These still go to him first: product decisions, any PR or Jira comment (exact text), deploys and infrastructure changes.

For ticket work this replaces the generic `/review-loop` prompt: the reviewers are PAVEL and ponytail, and the loop runs until both are clean, with no round cap.

Skills used: jotix, tdd, ponytail, git-commit, pavel-review, ponytail-review and open-pull-request. Your skill list has their paths.

## 1. Set up

- Read the ticket with its comments, and each repo's own conventions: `AGENTS.md`, `CLAUDE.md`, `docs/`, ADRs.
- Assign the ticket to Esteban and move it to In Progress. Transitions differ by state, so list the valid ones and pick the one leading there.
- Add or update the jotix todo for the ticket (`-t <KEY>`).
- Create one worktree per repo, on a branch starting with the lowercase key:
  ```bash
  git -C ~/Work/<repo> fetch origin
  git -C ~/Work/<repo> worktree add ~/Work/worktrees/<repo>-<key> -b <key>-<slug> origin/<base>
  ```

Done when the ticket is In Progress and assigned, the todo exists, and every worktree is on its branch.

## 2. Implement

Delegate to `worker` subagents with `model: "anthropic/claude-opus-5-6"`. One writer per worktree; run workers in parallel only across different worktrees. For big tasks set `options.timeoutMs: 5400000`: the default 30 minutes can stop a worker mid-report.

Workers start cold: they get the repo's `AGENTS.md` but neither the global one nor any skill list. Each brief carries the ticket and acceptance criteria, the worktree path and base branch, the repo's convention files, decisions made so far, the absolute paths of the tdd, ponytail and git-commit skills, and these rules:

- **TDD**: write the failing test, run it and see it fail, then implement (tdd skill). Name the test seams in the brief; that settles the skill's "confirm the seams" step.
- **DRY**: reuse existing code; generalise it rather than copy it.
- **YAGNI**: implement by the ponytail skill, and leave pre-existing code outside the ticket alone.
- **Comments**: follow "Code comments" in `~/.config/pi/agent/AGENTS.md`.
- **Checks**: use the repo's own commands (`mise run check`, its npm, rspec or rubocop commands) on the specs the change affects; CI runs the full suite.
- **Commits**: git-commit skill. Refactor and feature in separate commits.
- **Incidental problems** (rotted test, vacuous assertion, masked bug): fix in a commit holding only that change, then stop and report it.
- **Report**: changed files, commits, commands with results, test counts.

Bring every incidental fix and every open product question to Esteban, and wait for his answer before continuing.

Done when checks pass and every worktree is committed and clean.

## 3. Review until clean

Each round runs both reviews on the committed branch, in parallel:

- **PAVEL** per the pavel-review skill. Pass every paired repo of the same change as `--related <worktree>`.
- **ponytail** by a `reviewer` subagent on the same Opus model, told to read and follow the ponytail-review skill. It has no shell, so give it the worktree path, the changed files (`git diff --name-only origin/<base>...HEAD`), the diff saved to `/tmp/<key>-review.diff`, and a base checkout: `git worktree add --detach /tmp/<key>-base origin/<base>`.

Then:

- Fix every PAVEL `NEW`/`OPEN` finding, every ponytail Must fix and Should fix, and cheap Nice to haves, with an Opus worker under the same rules (test first).
- A finding that is intended by the ticket or Esteban's decision: record the reason with `pavel review reply`.
- A finding that needs a product decision: ask Esteban; keep the current behaviour until he answers.
- Start the next round.

Done when one round has PAVEL `✔ Clean` and ponytail `Verdict: Ship.`. Remove `/tmp/<key>-base` with `git worktree remove`.

## 4. Ship

- Rebase each branch: `GIT_SEQUENCE_EDITOR=true git form` onto the default branch, or `GIT_SEQUENCE_EDITOR=true git forb <parent-branch>` for a stacked branch. In a worktree these fail when the target branch is checked out elsewhere (the main clone holds `main`); then run `git fetch origin && GIT_SEQUENCE_EDITOR=true git rebase -i origin/<target>`.
- Re-run the checks, then push: `git push -u origin HEAD` the first time, `git lease` after a rebase.
- Open PRs per the open-pull-request skill: each body describes its own change and links another PR only when it depends on it. Stacked PRs base on the parent branch. Merge order and deploy commands go in the report below.
- Later changes follow the git-commit skill's human-review check: fold and `git lease` before any human review, new commits on top after.

## 5. Report

Give Esteban a brief status:

- PR links, and what changed in each
- review results: PAVEL rounds and final state, ponytail verdict
- test counts
- open decisions
- what he must do: merge order, deploy and infrastructure commands

Then add open decisions and blockers to the jotix todo as comments (jotix skill) and log the outcome in today's daily memory.
