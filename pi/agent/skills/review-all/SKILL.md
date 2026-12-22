---
name: review-all
description: Runs all three reviewers (PAVEL, ponytail-review, code-review) on a committed branch at once and merges their findings into one ranked list. Use when Esteban asks for a full review, "all three reviews" or "review-all", or when another skill calls for it.
argument-hint: "[ticket key] [base branch]"
---

# Review all

Three independent reviews of one branch, merged into one report. This skill reports; whoever called it decides what to fix.

| Reviewer | Skill | Question | Runs as |
|---|---|---|---|
| PAVEL | pavel-review | Is there a bug or a broken repo convention? | its own CLI process |
| ponytail | ponytail-review | Is it safe, tested, fast enough and lean? | one `ponytail-reviewer` subagent |
| code-review | code-review | Does it follow the repo's standards, and do what the ticket asked? | two `code-reviewer` subagents, Standards and Spec |

Your skill list has each skill's path. Read pavel-review and code-review before starting; `ponytail-reviewer` loads its own.

## 1. Pin the inputs

- **Checkouts**: the current repo, plus any paired repo that holds the other half of the change.
- **Base**: `origin/<default branch>`, freshly fetched, or the parent branch for a stacked PR.
- **Ticket**: the key Esteban gave, else the one in the branch name. Fetch its text and comments. With no ticket, skip Spec and say so in the report.

All three review commits. When a checkout has uncommitted changes, say so and stop.

## 2. Run them together

1. Start PAVEL for each checkout per its skill, with paired repos as `--related` and `--base` for a stacked PR. It returns at once.
2. Launch every subagent in one `subagent` call, using `tasks` and `async: false`:
   - **ponytail** (`ponytail-reviewer`), one per checkout.
   - **Standards** (`code-reviewer`), one per checkout: the brief from code-review.
   - **Spec** (`code-reviewer`), one for the whole change: the brief from code-review, the ticket text pasted in, and every checkout, so work done in a paired repo counts.
3. Collect PAVEL with `pavel review wait`.

Subagents start cold. Give each one the checkout path, the base, the paired checkouts, and any findings already rejected, with the reasons, so they come back only with new evidence.

## 3. Check and merge

Confirm each finding against the code. Drop the ones that are wrong, keeping the reason. Join duplicates into one finding that names every reviewer who raised it.

This merged list replaces code-review's rule to keep its two axes apart; the reviewer label keeps the source visible.

## 4. Report

- **Verdict**: ready, or the finding numbers to fix first.
- **Findings**, numbered and ranked as Must fix, Should fix, Optional. Each has the location, what goes wrong in plain words, the smallest fix, and which reviewers found it. A missing or wrongly built ticket requirement is a Must fix. Code smells and ponytail's Nice to haves are Optional.
- **Rejected**: each wrong finding and why, in one line.
- **Coverage**: each reviewer's own result, and any that failed or was skipped.
