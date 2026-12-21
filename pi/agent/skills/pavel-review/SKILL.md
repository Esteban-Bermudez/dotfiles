---
name: pavel-review
description: Runs Paved's PAVEL code reviewer (paved-ops-github actions/code-review) locally on a branch with `pavel review` and reports its findings. Use when the user asks for a PAVEL review, a local code review, or to re-run one.
---

# PAVEL review, locally

`pavel review` runs the CI reviewer against a local branch and prints what CI
would post. Install it with
`go install github.com/paved/pavel-cli/cmd/pavel@latest`.

This skill runs the review and reports it. Fixing, committing, pushing and pull
requests stay with the user.

## Steps

1. **Check the tree is clean.** The reviewer reads the working tree, so `start`
   refuses uncommitted changes. Say so and stop if it does. If `start` reports
   a missing tool or a `gh` error, run `pavel doctor` and report what it lists.
2. **Start a round**, passing any other repo that is half of the same change as
   `--related` so the reviewer checks the contract between them:
   ```bash
   pavel review start --repo ~/Work/repo-a [--related ~/Work/repo-b]
   ```
   It runs the round in tmux session `PAVEL`, or in the background without
   tmux, and returns.
3. **Wait** with `pavel review wait --repo <repo>`, using a bash timeout of
   about 3000 seconds. It blocks until the round ends and prints the result.
4. **Report** each `NEW` and `OPEN` finding with its location, in plain words.
   `FIXED` rows are closed. A round with `✔ Clean` has nothing open.

## Re-running

Open findings carry into the next round, which marks the ones the code now fixes
as `FIXED`. When the user says a finding is intended, record their reason before
re-running:

```bash
pavel review reply --repo <repo> r1-2 "Intended: the Ad Network does the same."
pavel review start --repo <repo>
```

## Reference

`pavel review --help` and `pavel review <command> --help` list every command and
flag. The harness defaults to `claude` on CI's model; `--harness opencode|pi`
and `--model` change it. Rounds are kept under `$PAVEL_REVIEWS_DIR`, or the XDG
state directory, in `<ticket>/<repo>/round-NNN/`.
