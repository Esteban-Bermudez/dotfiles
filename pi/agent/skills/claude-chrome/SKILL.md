---
name: claude-chrome
description: Drives Esteban's real, signed-in Chrome through headless Claude Code and the Claude in Chrome extension. Use when the user asks to open a website, click through a web UI, check what a page shows, or test something in the browser.
---

# Browser automation through headless Claude Code

pi has no browser tools. `claude -p --chrome` runs a headless Claude Code
session that controls Esteban's own Chrome through the Claude in Chrome
extension: his tabs, his cookies, his logins (including paved.com admin).

## Steps

1. **Write the task** as a self-contained brief. Claude Code sees none of this
   conversation. Include:
   - The start URL and each click or page, in order.
   - **Scope**: navigation and reading only, unless the user explicitly asked
     for a change. Name exactly what may be submitted or saved when they did.
   - **Stop points**: a login page, a confirmation dialog, or a missing link.
     It reports what it sees instead of guessing.
   - **Report**: the final URL, the page title, what the page shows, and each
     step taken.
2. **Run it** from `/tmp` with a bash timeout of about 300 seconds. Pass the
   prompt on stdin: `--allowedTools` is variadic and swallows a positional
   prompt.
   ```bash
   cd /tmp && cat <<'EOF' | claude -p --chrome --allowedTools "mcp__claude-in-chrome__*" --output-format json \
     | python3 -c "import json,sys;d=json.load(sys.stdin);print('session:',d['session_id']);print(d['result'])"
   <brief>
   EOF
   ```
3. **Continue** the same browser session for follow-ups by resuming it. The
   tab and its context carry over:
   ```bash
   cd /tmp && echo "<follow-up>" | claude -p --chrome --resume <session_id> \
     --allowedTools "mcp__claude-in-chrome__*" --output-format json | python3 -c "..."
   ```
4. **Report** the result in plain words. When it stopped on an ambiguity, give
   the user its options and wait for their choice.

## Gotchas

- The extension must be installed and Chrome open. If the result says the
  browser extension is not connected, ask the user to open Chrome and check
  the extension.
- Every action happens in the real signed-in profile. Admin pages are live
  production. Anything that writes data needs the user's explicit instruction
  for that exact action.
