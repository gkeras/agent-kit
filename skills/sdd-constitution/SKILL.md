---
name: sdd-constitution
description: Sets up Spec-Driven Development for a project by creating specs/mission.md, specs/tech-stack.md and specs/roadmap.md (a backlog of user stories) through an interview, on a docs branch, and replacing AGENTS.md with a short pointer. Use when a project has no specs/ folder yet, or the user says "constitution", "set up SDD", or "create mission, tech stack and roadmap". Does not write application code.
---

# SDD Constitution

Creates the three project-level files every later feature reads. Templates are in this skill's `assets/` folder. Do not touch application code. This skill is project-agnostic: everything specific to the project goes into the files it writes, never into the skills.

## Workflow

### 1. Branch
Make sure the working tree is clean, then `git checkout -b docs/constitution`. If the repo has no commits yet, ask the user how to proceed.

### 2. Gather context
Read what exists: README, notes or vision files, design drafts, **the existing `AGENTS.md` (its rules must be migrated, not lost)**, manifests, and the folder structure. For an existing codebase or scaffold, derive the stack from real files instead of asking the user to recite it.

### 3. Interview
Ask at most 5 questions in one message (use your question tool if you have one, otherwise plain text): the core idea and audience, what v1 includes and excludes, hard constraints, the first thing worth shipping. Skip anything already answered. Wait for answers.

### 4. Write the files, one at a time
Show each file and wait for approval before the next.

- **`specs/mission.md`** (the why): core idea, audience, domain terms, principles, v1 scope, non-goals. Template: `assets/mission.md`.
- **`specs/tech-stack.md`** (technical constraints): stack, architecture rules, data rules (only if the project stores data). Move any project-specific architecture or data decisions here. Template: `assets/tech-stack.md`.
- **`specs/roadmap.md`** (what, in order): phases of one-line user stories. Template: `assets/roadmap.md`. Rules:
  - Story format: `As a <user>, I want <task>, so that <benefit>.`
  - Phase 1 is a walking skeleton: the thinnest end-to-end slice a user can actually use. Never organize work by layer.
  - Each story is small, valuable and testable. Technical work that serves no user goes inside a story's plan, or is labeled `enabler` (rare).
  - Future ideas go under `## Later`.

If a template cannot be read, use its section headings as listed above.

### 5. Protect private notes
Make sure `.gitignore` exists and contains `specs/**/learned.md`. Show the change and wait for approval. Explain in one line that `learned.md` files hold the user's private learning notes and must never be committed.

### 6. Link it
Update `AGENTS.md` using `assets/AGENTS.md`: migrate any existing project rules you gathered in step 2, and fill in conventions, verification commands (verify each exists; mark unknown ones "to configure"), and git rules. Show `AGENTS.md` and wait for approval.

### 7. Teach and stop
Explain what each file is for and what goes wrong without it, including why `learned.md` is ignored by git, then ask one comprehension check (a "what happens if...?" question the user answers in words). Suggest a `docs:` commit message. Do not commit or merge.

## Constraints
- Do not invent facts. Ask or mark "unknown".
- Keep each file short enough to re-read at the start of every session.
- Never write personal learning notes into committed files.
