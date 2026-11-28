---
name: feature-spec
description: Starts a new feature from the next unchecked user story in specs/roadmap.md. Creates a feature branch, interviews the user, and writes a dated spec folder under specs/ with requirements.md, plan.md and validation.md. Stops for user approval before any implementation. Use when the user says "feature spec", "next story", "next phase", "start the next feature", or "spec this story".
---

# Feature Spec

Adapted from the DeepLearning.AI SDD course skill. Writes specs only, never production code. Templates are in this skill's `assets/` folder. Project-specific rules come from `specs/tech-stack.md`, not from this skill.

## Workflow

### 1. Read the constitution
Read `specs/mission.md`, `specs/tech-stack.md` and `specs/roadmap.md` first, so the interview questions are informed.

### 2. Pick the story
The next story is the first `- [ ]` item in the first phase that is not fully checked. Ignore `## Later`. If the story is too big to ship as one small vertical slice, propose a split and ask the user before continuing.

### 3. Create the branch
Make sure the working tree is clean (if not, tell the user and stop). Then create the branch from an up-to-date default branch, named per the Git rules in `AGENTS.md` (default: `feat/<kebab-story-name>`).

### 4. Interview, before writing any file
Ask exactly **3 questions in one message** (use your question tool if you have one, otherwise plain text):

| Header | Focus |
|---|---|
| **Scope** | What the user can do when this ships: behavior, data, what is out |
| **Decisions** | Product choices that shape behavior (not technology choices) |
| **Context** | Constraints, existing patterns, open questions |

Wait for all answers. At most one follow-up round if answers are ambiguous.

### 5. Write `specs/YYYY-MM-DD-<feature-name>/`
Each file starts with `Status: Draft`. Only the user sets `Approved`.

- **`requirements.md`** (WHAT and WHY, in behavior terms). Template: `assets/requirements.md`. Sections: Story, Purpose, Scope (in/out), Behavior (`R1, R2...`), Edge cases (`E1, E2...`), Open questions (empty before approval). **Forbidden:** library or package names, query or schema code, source file paths, code, test names. Test: if swapping a library would make a sentence false, move it to `plan.md`.
- **`plan.md`** (HOW). Template: `assets/plan.md`. Sections: Approach and decisions (two options with trade-offs each, marked `pending user` until chosen), Persistence (only if the feature stores data: what is stored and which data rules from `tech-stack.md` apply), Affected files, Tasks (numbered `- [ ]`, each one reviewable diff naming its tests), Concepts likely new to the user, Rules check against `specs/tech-stack.md`.
- **`validation.md`**. Template: `assets/validation.md`. Sections: Automated (verification commands from `AGENTS.md` plus specific tests tagged with the `R`/`E` ids they cover), Manual (steps and expected results), Definition of done, What I learned (left empty).

If a template cannot be read, use the section lists above.

### 6. Link the story
In `specs/roadmap.md`, append `(spec: specs/YYYY-MM-DD-<feature-name>)` to the story.

### 7. Consistency check, then stop
Compare the three files with the constitution. Report any contradiction instead of resolving it silently. Ask the user to review. Do not start implementing, and do not commit unless asked (suggest a `docs:` commit message).

## Constraints
- No new dependencies without user approval.
- Follow existing conventions. Keep the slice small and independently shippable.
- Teach while specifying: when a decision involves a concept the user may not know, ask one line whether they know it, then explain it briefly (the problem it solves, how it works, a small example) before asking them to choose between the two options.
