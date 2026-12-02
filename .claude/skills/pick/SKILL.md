---
name: pick
description: Take one GitHub issue and do it properly, start to finish - agree scope, approach and testing with the user, plan, build, run the checks, commit with "Refs #N", then run /any-regrets. Use when the user types /pick (lists open issues) or /pick <number> (starts on that issue).
argument-hint: "[issue number]"
---

# /pick

Argument: $ARGUMENTS

## No number: show what's open

Run `gh issue list --state open --limit 50` and show the issues as a short list: number, title, label. Then ask which one to start. Stop there.

## With a number: do issue #N

### 1. Read it
- `gh issue view N --comments`. If it's closed or doesn't exist, say so and stop.
- Read the code it points to, and anything else it touches. Check the current state: it may already be partly done.

### 2. Ask before starting
Use AskUserQuestion, in one call, for the three things below. Give concrete options from what you found, with your recommendation first.
- **Out of scope:** what this issue will *not* cover (related things you noticed that should wait).
- **Approach:** the ways it could be done. If there's a real choice, use /pros-and-cons to lay it out.
- **Testing:** whether it can actually be tested here (headless Chrome render, screenshots, the CLAUDE.md checks) or needs the user to check something on a phone or in the shop. Say which parts you can't verify.

### 3. Run the plan past the user
Write the plan as a short numbered list: what changes, where (by constant or function name), and how you'll check it. Wait for the user's OK. If they change it, follow their version.

### 4. Build it
- Follow CLAUDE.md: edit `malben-trainee.html`, keep the user's wording, nothing private in the page.
- Look at the result: render it in headless Chrome and look at a screenshot, in Hebrew and English, and at phone width when layout changed.

### 5. Run the checks
Rebuild `docs/` (`python3 build_app.py`), then run the three checks in CLAUDE.md. All must print `PASS`. If one fails, find the real cause and fix it. Don't weaken the check.

### 6. Commit and push
- Commit the source and `docs/` together. End the subject or body with `Refs #N`, never `Fixes`/`Closes`, so the issue stays open until it's really done. Add the attribution line from the system reminder.
- Push. Never force-push.
- Republish the claude.ai copy (see CLAUDE.md).
- If more work is needed for the issue, add a comment on it saying what's done and what's left (`gh issue comment N`).

### 7. Finish
Run /any-regrets. It decides whether the issue can be closed.
