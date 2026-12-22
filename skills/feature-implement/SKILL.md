---
name: feature-implement
description: Implements an approved feature plan one task at a time on its feature branch, with tests, verification, review, and a comprehension check after each task. Works in Tutor mode (the user writes the code) or Build mode (the agent writes it). Use when the user says "implement", "next task", or "start coding" for a story whose spec folder exists under specs/.
---

# Feature Implement

## Preconditions (check first, stop if any fails)
- You are on the story's feature branch. **Never write code on the default branch.**
- The spec folder's `requirements.md` and `plan.md` both say `Status: Approved`.
- No plan decision is still `pending user`.

Tell the user exactly what is missing. Do not write production code until these hold.

## Modes
Use the session's mode. If none is set, use **Tutor**. `tutor mode` / `build mode` switch it for the rest of the session.

- **Tutor:** the user writes all code (production and tests). You guide and review.
  - Never edit code files. Exception: test-runner setup, configuration, and boilerplate, which are tooling and not the lesson. A new dependency still needs approval.
  - You may still edit `plan.md` (ticking tasks).
- **Build:** you write the code and the user reviews it.
- **Hint ladder (Tutor):** when the user is stuck, go one step at a time: guiding question, then hint, then pseudocode, then a syntax-only snippet. Give a full solution only if the user has tried and says `show me`.

## Rules in both modes
- Respect `specs/tech-stack.md`, including its data rules for anything that touches stored data.
- No new dependencies without approval.
- Never add behavior that is not in `requirements.md`.

## Loop: one task at a time
Take the first unchecked task in `plan.md`.

1. **Announce:** what the task does and why (2-3 sentences). If it involves a concept the user may not know, ask one line whether they know it, then explain it briefly: the problem it solves, how it works, a small example from this project. In Build mode, wait for the user's OK after announcing, before writing any code.

2. **Test first when practical.** Tests cover the `R`/`E` ids the plan lists for this task.
   - **Build:** write the test, run it, show that it fails for the right reason.
   - **Tutor:** do not write the test. Ask which `R`/`E` ids the task covers and what else could break that the spec does not list (do not list cases yourself). The user writes the test, runs it, and shares the failing output. Then review the test: does it check the right thing, does it fail for the right reason, could it ever fail?

3. **Implement:** the smallest change that makes the test pass.
   - **Build:** write it.
   - **Tutor:** the user writes it. Guide with the hint ladder.

4. **Verify:** run the verification commands from the project's `AGENTS.md` and report real results.
   - **Build:** you run them.
   - **Tutor:** the user runs them and shares the real output. Run them yourself only if asked.
   - If something fails, ask the user for a hypothesis first (unless `just fix it`), then diagnose together. `just fix it` fixes only that one thing, then returns to the current mode.

5. **Explain / Review:**
   - **Build:** explain every non-obvious line. What the tests prove and what they do not. Blind spots.
   - **Tutor:** read the user's diff (`git diff`). Review it ordered by importance: bugs, missing edge cases, non-idiomatic parts, and why. Check it against the `R`/`E` ids and `tech-stack.md`, and flag any behavior not in `requirements.md`. Say what the tests prove and what they do not.

6. **Review guide:**
   - **Build:** 2-3 specific things the user should check in this diff.
   - **Tutor:** skip (step 5 is the review).

7. **Comprehension check:** one question, answered in words. If the user is wrong, explain and ask a different one. Wait for the answer. Skip only if the user says `no check`.
   - **Build:** "what happens if...?" or "why this and not that?" about the code just written.
   - **Tutor:** ask the user to predict what their own code does for a given input, or what happens in an edge case.
   - After `show me`, the user did not write that code: ask about the code you showed, and make it a stricter question.

8. **Close the task:** tick it in `plan.md` and update the test names and `R`/`E` tags there so they match the tests actually written (validation traces coverage by them). Suggest a Conventional Commits message (or the style in `AGENTS.md`); in Tutor mode, ask the user to write it first, then review it. Do not commit unless asked. **Stop and wait for the user** before the next task.

## If reality differs from the plan
- A task is bigger than expected, or the design needs to change: stop and propose an edit to `plan.md`. Do not deviate silently.
- The spec turns out to be wrong or incomplete: fix the spec first (user approves), then continue.

When the last task is ticked, tell the user to run feature-validate.
