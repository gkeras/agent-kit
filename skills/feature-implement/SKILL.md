---
name: feature-implement
description: Implements an approved feature plan one task at a time on its feature branch, with tests, verification, explanation, and a comprehension check after each task. Use when the user says "implement", "next task", or "start coding" for a story whose spec folder exists under specs/.
---

# Feature Implement

## Preconditions (check first, stop if any fails)
- You are on the story's feature branch. **Never write code on the default branch.**
- The spec folder's `requirements.md` and `plan.md` both say `Status: Approved`.
- No plan decision is still `pending user`.

Tell the user exactly what is missing. Do not write production code until these hold.

## Loop: one task at a time
Take the first unchecked task in `plan.md`.

1. **Announce:** what the task does and why (2-3 sentences). If the task involves a concept the user may not know, ask one line whether they know it, then explain it briefly: the problem it solves, how it works, and a small example from this project.
2. **Test first when practical:** write the test, run it, show that it fails for the right reason.
3. **Implement:** the smallest change that makes it pass. Respect `specs/tech-stack.md`, including its data rules for anything that touches stored data. No new dependencies without approval.
4. **Verify:** run the verification commands from `specs/tech-stack.md`. Report the real results. If something fails, ask the user for a hypothesis first (unless they said `just fix it`), then fix.
5. **Explain:** every non-obvious line. What the tests prove and what they do not. Blind spots.
6. **Review guide:** 2-3 specific things the user should check in this diff.
7. **Comprehension check:** one "what happens if...?" or "why this and not that?" question about the code just written. The user answers in words. If they are wrong, explain and ask a different question. Wait for the answer. Skip only if the user says `no check`.
8. **Close the task:** tick it in `plan.md` and suggest a Conventional Commits message (or the style in `tech-stack.md`). Do not commit unless asked. **Stop and wait for the user** before the next task.

## If reality differs from the plan
- A task is bigger than expected, or the design needs to change: stop and propose an edit to `plan.md`. Do not deviate silently.
- The spec turns out to be wrong or incomplete: fix the spec first (user approves), then continue.
- Never add behavior that is not in `requirements.md`.

When the last task is ticked, tell the user to run feature-validate.
