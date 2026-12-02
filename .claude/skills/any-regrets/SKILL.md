---
name: any-regrets
description: End-of-session review - look back over everything changed this session, fix anything sloppy, run the checks, write a short report in session-reports/, close issues that are really done, and commit. Use when the user types /any-regrets, says they're closing the session, or at the end of /pick.
---

# /any-regrets

Look back over this session's work with fresh eyes, clean it up, and leave a record.

## 1. Find what changed
- `git log --oneline` for this session's commits (since the session started, or since the last report in `session-reports/`), and `git status` for anything uncommitted.
- `git diff <first commit of the session>^ -- malben-trainee.html CLAUDE.md build_app.py` to read the whole change at once.

## 2. Look for anything sloppy
Read the diff, not just the commit messages. Look for:
- Text that isn't the user's wording, or English and Hebrew that say different things.
- Leftover code, unused data, debug lines, half-done changes, duplicated logic that should reuse something already there.
- Things that look right in one language or width but break in the other (render Hebrew and English, and phone width if layout changed).
- Anything private in the page or the repo: access codes, the locker code, phone numbers.
- `CLAUDE.md` out of date with how things are now (new constants, changed behaviour). Keep it about how things are, and name code by name, not line numbers.
- `TODO` placeholders that the user has since given the answer for.

Fix what you find. If a fix needs the user's decision, ask instead of guessing.

## 3. Run the checks
Rebuild `docs/` and run the three checks in CLAUDE.md. All must print `PASS`.

## 4. Write the report
Create `session-reports/YYYY-MM-DD.md` (add `-2`, `-3` if one exists for today). Keep it short:

```markdown
# Session YYYY-MM-DD

## Done
- <what changed, from the user's point of view> (#N if an issue)

## Fixed in review
- <sloppy things found and fixed now, or "Nothing">

## Open
- <questions the user hasn't answered, things left for later, issues still open and why>

## How it went
<Two or three honest sentences: what went smoothly, what took too long or needed correcting, anything to do differently.>
```

## 5. Close issues that are really done
For each issue referenced this session (`Refs #N` in commits), read its "Done when" list. Close it only if every point is done and checked: `gh issue close N --comment "<what was done, commit hashes>"`. If something's left, comment what's left and leave it open.

## 6. Commit and push
Commit the fixes and the report (`docs/` too if it changed), with the attribution line from the system reminder, and push. Never force-push. Republish the claude.ai copy if the page changed.

## 7. Tell the user
A few lines: what you fixed, the checks result, which issues you closed, and anything still open.
