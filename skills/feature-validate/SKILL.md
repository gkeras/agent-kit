---
name: feature-validate
description: Validates a finished feature against its requirements.md and plan.md, reports evidence for each item, records what the user learned, and prepares the merge. Use when all tasks in plan.md are done or the user says "validate", "check the feature", or "is it done".
---

# Feature Validate

## Workflow

1. **Run the verification commands** from AGENTS.md and confirm all automated tests listed in plan.md pass. Report the real output.
 Do not tick anything you did not run.
 
2. **Trace coverage:** for every requirement `R` and edge case `E` in `requirements.md`, name the test or manual check that proves it. List any with no coverage as gaps.

3. **Manual checks:** read ## Manual checks from plan.md, give the user the exact steps and expected results, and ask them to run them and report. Do not claim a manual check passed on their behalf.

4. **Report:** a short table of item, evidence, pass/fail. Fix failures or ask the user how to proceed. Do not hide or soften failures.

5. **Teach:** one comprehension check about the riskiest part of the feature: a "what happens if...?" question the user answers in words. If they are wrong, explain and ask a different one. Wait for the answer.

6. **What I learned:** the user writes this, not you.
   1. Ask the user to write 2-4 lines first: what surprised them, what was hardest, or which concept clicked in this feature (including anything the check in step 5 taught them). Wait for the answer. If they say "nothing", prompt once with something specific (e.g. "which test was hardest to write?").
   2. Review their lines against the code and `plan.md`'s "Concepts likely new to the user". Correct any technical inaccuracy, and flag at most one important concept they missed. Explain briefly why.
   3. The user turns their lines into short bullets starting with "I learned that...", keeping their own wording wherever it was correct. You may suggest edits, but do not rewrite their points. If they ask you to draft the bullets, draft them from their lines, not from your own list.
   4. Once the user approves, write the bullets into `plan.md` under `## What I learned`.

7. **Prepare the merge:** only after everything passes and the user confirms, tick the story in `specs/roadmap.md`, add a changelog entry if the project keeps a `CHANGELOG.md`, and suggest the final commit message. If the project has a remote, draft a pull request title and description from the validation report; otherwise suggest a local merge. **Do not merge.** The user merges.

Then suggest running replan after the merge.
