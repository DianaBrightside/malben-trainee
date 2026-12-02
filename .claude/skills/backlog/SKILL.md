---
name: backlog
description: Turn a note or idea into a GitHub issue for later, saying what's wrong, what "done" looks like, and where in the code to look. Use when the user types /backlog <idea> or asks to save something for later.
argument-hint: <note or idea>
---

# /backlog

Save the user's note as one GitHub issue on `DianaBrightside/malben-trainee`, so a later session can pick it up cold.

The note is: $ARGUMENTS

If the note is empty, ask what to save and stop.

## Steps

1. **Understand the note.** If pasted Hebrew looks reversed, decode it (see CLAUDE.md). If the note is unclear in a way that changes the issue, ask one short question. Otherwise don't ask.
2. **Find where to look.** Search `malben-trainee.html` (and `build_app.py`, `CLAUDE.md` if relevant) for the data or code involved. Name things by their constant or function name (`CLOSING`, `renderDrinks`, `PASTRY`), not line numbers.
3. **Check for duplicates.** `gh issue list --state open --search "<key words>"`. If one already covers it, tell the user and offer to add a comment there instead.
4. **Write the issue.** Title: short, plain, what should change (e.g. "Add recipes for the four sauces"). Body:

   ```markdown
   ## What's wrong
   <What's missing or broken now, in one or two sentences. The user's own words when they gave them.>

   ## Done when
   - [ ] <Something you can see or check on the page>
   - [ ] <...>

   ## Where to look
   - `<CONSTANT or function>` in `malben-trainee.html`: <why>

   ## Notes
   <Anything from the user that a later session needs: exact wording they want, open questions. Leave out if none.>
   ```

   Add a label if one clearly fits (`bug`, `enhancement`, `documentation`).
5. **Check before posting.** The repo is public, so the issue is too. Leave out access codes, the locker code, phone numbers, staff names and anything else private. If the note needs private details to make sense, write the issue without them and tell the user.
6. **Create it** with `gh issue create --title "..." --body-file <file in the scratchpad> [--label ...]`.
7. **Reply** with the issue number and link, in one line.

Don't start doing the work. /backlog only saves it.
