---
name: replan
description: Revises the project constitution between features on a docs branch. Reviews specs/roadmap.md, specs/tech-stack.md, specs/mission.md, any design drafts and the skills against what was just built and learned, and proposes edits for approval. Use after a story is merged, or when the user says "replan", "update the roadmap", or "what's next".
---

# Replan

Run after each merged story. Keep it short. Propose edits as a diff and apply only what the user approves.

## Workflow

1. **Branch:** make sure the default branch is up to date and the tree is clean, then create `docs/replan-<story-name>` (or the docs naming in `tech-stack.md`).
2. **Review what happened:** read the finished spec folder (especially `What I learned` and any surprises) and the current code state.
3. **Roadmap:** is anything done, wrong, missing, too big, or in the wrong order? Promote items from `## Later`, split big stories, add discovered work. Keep every story a one-line user story and every phase independently shippable.
4. **Tech stack:** did a decision change? Was an architecture or data rule missing (something that went wrong or nearly did)? Are the verification commands still right?
5. **Design drafts:** if `tech-stack.md` mentions design drafts or reference documents, compare them with what was actually built. Update them where the design changed on purpose and flag unintended differences. The built code stays the truth.
6. **Mission:** has the core idea or v1 scope drifted? Flag it. Do not rewrite the mission without the user's say.
7. **Skills and process:** did any step of the SDD skills get in the way or get skipped? Propose small, project-agnostic edits to the skills.
8. **Consistency:** list contradictions between mission, tech-stack, roadmap, `AGENTS.md`, and the code. Report them; do not resolve silently.
9. **About me:** from the `What I learned` entries, suggest wording for the user's own "About me" notes (what is now comfortable, what is still new). The user keeps these in their global agent instructions; do not edit files outside the project.
10. **Propose, then apply:** show the changes, let the user approve each, apply them, and suggest a `docs:` commit message.
11. **Next:** name the next story and suggest running feature-spec.
