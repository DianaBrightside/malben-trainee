---
name: pros-and-cons
description: Before the user has to choose between options (approaches, designs, wordings, tools), show a quick pros/cons table, be honest about the downsides of the option you'd pick, then recommend one and say why. Use whenever there is a real choice for the user to make, or when they type /pros-and-cons.
argument-hint: "[the choice to make]"
---

# /pros-and-cons

The choice: $ARGUMENTS (if empty, use the choice that's in front of the user right now).

Only use this for a real choice, where the options differ in ways the user cares about. If one option is plainly right, just say so and go on.

## Format

1. **One line** saying what's being decided.
2. **A table**, 2–4 options, one row each:

   | Option | Pros | Cons |
   |---|---|---|
   | A: <short name> | <what it's good at> | <what it costs or risks> |

   Keep each cell short. Put real costs in the cons: more work, harder to change later, can't be tested here, more for staff to read, something public. Don't pad either side.
3. **The downside of your pick:** one or two sentences on what's worse about the option you recommend, said plainly.
4. **Recommendation:** which one, and why, in two or three sentences. Tie it to what the user has said matters (simple, solid, easy to maintain, clear for new staff).

Then wait for the user to choose. If they choose another option, go with theirs without arguing.
