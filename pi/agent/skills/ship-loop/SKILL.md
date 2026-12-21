---
name: ship-loop
description: Esteban's end-to-end ticket loop - Jira and jotix setup, a worktree, test-first implementation, PAVEL reviews until clean with ponytail and code-review passes, then rebased PRs and a status report. Use when Esteban asks to implement a ticket end to end, to "follow the loop", or for "TDD, DRY, YAGNI, PAVEL and ponytail until clean, then PRs".
---

# Ship loop

Asking for this loop is Esteban's go-ahead to move the ticket, update its jotix todo, run subagents, commit, push and open PRs; the "wait for the user" steps in the skills below are already satisfied. These still go to him first: product decisions, any PR or Jira comment (exact text), deploys and infrastructure changes.

For ticket work this replaces the generic `/review-loop` prompt.

Skills used: jotix, tdd, ponytail, git-commit, pavel-review, ponytail-review, code-review and open-pull-request. Your skill list has their paths.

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

Write a small, single-repo change yourself. Use `worker` subagents when the ticket is big enough to crowd your context, or when repos can be built in parallel.

Whoever writes the code, here and for review fixes, follows these rules:

- **TDD**: write the failing test, run it and see it fail, then implement (tdd skill). The ticket's acceptance criteria settle the test seams, so the skill's "confirm the seams" step needs no answer from Esteban.
- **DRY**: reuse existing code; generalise it rather than copy it.
- **YAGNI**: implement by the ponytail skill, and leave pre-existing code outside the ticket alone.
- **Comments**: follow "Code comments" in `~/.config/pi/agent/AGENTS.md`.
- **Checks**: use the repo's own commands (`mise run check`, its npm, rspec or rubocop commands) on the specs the change affects; CI runs the full suite.
- **Commits**: git-commit skill. Refactor and feature in separate commits.
- **Incidental problems** (rotted test, vacuous assertion, masked bug): fix in a commit holding only that change, then stop and report it.

Bring every incidental fix and every open product question to Esteban, and wait for his answer before continuing.

Done when checks pass and every worktree is committed and clean.

### Briefing a worker

Launch with `model: "anthropic/claude-opus-5-6"`, one writer per worktree. For big tasks set `options.timeoutMs: 5400000`: the default 30 minutes can stop a worker mid-report.

Workers start cold: they get the repo's `AGENTS.md` but neither the global one nor any skill list. Each brief carries the ticket and acceptance criteria, the worktree path and base branch, the repo's convention files, decisions made so far, the test seams, the absolute paths of the tdd, ponytail and git-commit skills, and the rules above. Ask it to report changed files, commits, commands with results, and test counts.

## 3. Review

Reviews run on the committed branch:

1. **Opening round**: PAVEL and ponytail in parallel.
2. **PAVEL rounds**: fix, then run PAVEL again until it is `✔ Clean`. There is no round cap, because late rounds still find real bugs.
3. **Closing pass**, once: code-review, plus ponytail again if the code changed since the opening round.
4. If the closing pass led to code changes, repeat step 2.

Done when PAVEL is `✔ Clean` on the final commit and every closing finding is fixed or answered. Then remove `/tmp/<key>-base` with `git worktree remove`.

### Running each reviewer

- **PAVEL**: per the pavel-review skill. Pass every paired repo of the same change as `--related <worktree>`.
- **ponytail**: one `reviewer` subagent told to read and follow the ponytail-review skill, given by absolute path.
- **code-review**: per that skill, with `origin/<base>` as the fixed point and the Jira ticket as the spec. Paste the ticket's text into the Spec brief; the skill's issue-tracker setup is not needed. Use `reviewer` for both of its subagents.

`reviewer` subagents run on `anthropic/claude-opus-5-6` and have no shell. Give each one the worktree path, the commit list, the changed files (`git diff --name-only origin/<base>...HEAD`), the diff saved to `/tmp/<key>-review.diff`, and a base checkout: `git worktree add --detach /tmp/<key>-base origin/<base>`.

### Handling findings

Confirm each finding against the code before acting on it.

- **Real**: fix PAVEL findings, ponytail Must fix and Should fix, and code-review findings that cite a repo rule or a line of the ticket.
- **Wrong or intended**: leave the code alone and record the evidence or the decision, with `pavel review reply` for PAVEL findings.
- **Needs a product decision**: ask Esteban; keep the current behaviour until he answers.
- **Optional** (ponytail Nice to have, code-review smells): list in the report. Fixing them adds code that needs its own review.

## 4. Ship

- Rebase each branch: `GIT_SEQUENCE_EDITOR=true git form` onto the default branch, or `GIT_SEQUENCE_EDITOR=true git forb <parent-branch>` for a stacked branch. In a worktree these fail when the target branch is checked out elsewhere (the main clone holds `main`); then run `git fetch origin && GIT_SEQUENCE_EDITOR=true git rebase -i origin/<target>`.
- Re-run the checks, then push: `git push -u origin HEAD` the first time, `git lease` after a rebase.
- Open PRs per the open-pull-request skill: each body describes its own change and links another PR only when it depends on it. Stacked PRs base on the parent branch. Merge order and deploy commands go in the report below.
- Later changes follow the git-commit skill's human-review check: fold and `git lease` before any human review, new commits on top after.

## 5. Report

Give Esteban a brief status:

- PR links, and what changed in each
- review results: PAVEL rounds and final state, ponytail verdict, code-review findings per axis
- findings rejected as wrong, with the reason, and optional ones left unfixed
- when PAVEL was still finding new bugs in round 4 or later: say so, and whether the PR should be split
- test counts
- open decisions
- what he must do: merge order, deploy and infrastructure commands

Then add open decisions and blockers to the jotix todo as comments (jotix skill) and log the outcome in today's daily memory.
