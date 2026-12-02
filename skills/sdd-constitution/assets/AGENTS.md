# Project Rules

- Follow the SDD workflow: `sdd-constitution` → `feature-spec` → `feature-implement` → `feature-validate` → `replan`.
- Write production code only inside `feature-implement` with an approved `requirements.md` and `plan.md`.
- During implementation, load only `specs/tech-stack.md` and the active `plan.md`.
- Architecture and data rules live in `specs/tech-stack.md`.

## Conventions
- **Language / style:** <e.g. TypeScript strict mode, Ruff formatting>
- **Naming:** <e.g. kebab-case files, PascalCase components>
- **Error handling:** <e.g. fail fast at boundaries, typed errors>
- **Folder layout:** <e.g. `src/` for source, `tests/` for tests>

## Verification commands
| Command | Run from | Status |
|---|---|---|
| ... | ... | works / to configure |

## Git (defaults, edit freely)
- Never work on the default branch. Use `feat/<story>` or `docs/<name>`.
- Merge via PR if a remote exists, otherwise local merge, only after validation passes.