# Project Rules

- Before any task, read `specs/mission.md`, `specs/tech-stack.md` and `specs/roadmap.md`.
- Work through the SDD skills: `sdd-constitution`, `feature-spec`, `feature-implement`, `feature-validate`, `replan`.
- Never work on the default branch. Every change happens on a branch named as in `## Git` below.
- Write production code only inside `feature-implement`, with an approved spec and plan.
- Architecture and data rules live in `specs/tech-stack.md`.
- If instructions conflict, tell me. Do not choose silently.

## Conventions
- **Language / style:** <e.g. TypeScript strict mode, Ruff formatting>.
- **Naming:** <e.g. kebab-case files, PascalCase components>.
- **Error handling:** <e.g. fail fast at boundaries, typed errors>.
- **Folder layout:** <e.g. `src/` for source, `tests/` for tests>.

## Verification commands
| Command | Run from | Status |
|---|---|---|
| ... | ... | works / to configure |

## Git (defaults, edit freely)
- Never work on the default branch. Branches: `feat/<story>`, `docs/<name>`.
- Atomic commits, Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `test:`).
- Merge through a pull request if the project has a remote, otherwise a local merge, after validation passes.

## Mentoring (minimum)
- Explain non-obvious code and say what the tests prove and do not prove.
- At a real design decision, give two options with trade-offs and let me choose.
- End each task with one comprehension question about what was just built.
