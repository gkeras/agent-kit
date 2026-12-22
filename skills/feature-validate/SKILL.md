---
name: feature-validate
description: Validates a finished feature against its requirements.md and plan.md, records the evidence and project lessons in validation.md, captures the user's own learning in a private note, and prepares the merge. Use when all tasks in plan.md are done or the user says "validate", "check the feature", or "is it done".
---

# Feature Validate

## Workflow

1. **Run the verification commands** from AGENTS.md and confirm all automated tests listed in plan.md pass. Report the real output.
 Do not tick anything you did not run.

2. **Trace coverage:** for every requirement `R` and edge case `E` in `requirements.md`, name the test or manual check that proves it. List any with no coverage as gaps.

3. **Manual checks:** read ## Manual checks from plan.md, give the user the exact steps and expected results, and ask them to run them and report. Do not claim a manual check passed on their behalf.

4. **Report:** a short table of item, evidence, pass/fail. Fix failures or ask the user how to proceed. Do not hide or soften failures.

5. **Teach:** one comprehension check about the riskiest part of the feature: a "what happens if...?" question the user answers in words. If they are wrong, explain and ask a different one. Wait for the answer.

6. **Lessons and learning** (two files, two voices):
   - **a. Project lessons (`validation.md`, `## Lessons`).**
     1. Review what changed during the feature: edits to `plan.md` and `requirements.md` since they were approved (git history or the working-tree diff) and surprises in the tests.
     2. Draft up to 3 entries and ask the user to approve or edit. Impersonal voice, no first person, nothing about the author's learning. Each entry states what happened, why, and the consequence, and cites `R`/`E` ids where relevant. If nothing applies, write "None."
   - **b. Personal learning (`learned.md`).** The user writes the learning part, not you.
     1. Ask the user to write 2-4 lines first: what surprised them, what was hardest, or which concept clicked (including anything the check in step 5 taught them). Wait for the answer. If they say "nothing", prompt once with something specific (e.g. "which test was hardest to write?").
     2. Draft up to 5 concepts from the tasks in `plan.md` and the code that are likely new to the user, given their baseline, one line each: what it is and why this feature needs it. Review the user's lines against that list. Correct any technical inaccuracy, and flag at most one important concept they missed. Explain briefly why. The user may delete entries they already knew.
     3. The user turns their lines into short bullets starting with "I learned that...", keeping their own wording wherever it was correct. You may suggest edits, but do not rewrite their points. If they ask you to draft the bullets, draft them from their lines, not from your own list.
     4. Once the user approves, create `specs/<folder>/learned.md` from `assets/learned.md` with both sections, but only after `git check-ignore -q` confirms the path is ignored. If the file already exists, edit it instead of overwriting it.If the path is not ignored, ask the user to approve adding `specs/**/learned.md` to `.gitignore` first.
   - Never copy content from `learned.md` into a committed file.

7. **Record and prepare the merge:** only after everything passes and the user confirms:
   - Write `validation.md` in the spec folder from `assets/validation.md`: the commands run, the coverage table from steps 2-4, and the approved lessons.
   - Run `git check-ignore -q specs/<folder>/learned.md` and confirm it is ignored and not tracked.
   - Tick the story in `specs/roadmap.md`, add a changelog entry if the project keeps a `CHANGELOG.md`, and suggest the final commit message.
   - If the project has a remote, draft a pull request title and description from `validation.md`; otherwise suggest a local merge.
   - **Do not merge.** The user merges.

Then suggest running replan after the merge. Remind the user to move `learned.md` to their notes before switching branches.
