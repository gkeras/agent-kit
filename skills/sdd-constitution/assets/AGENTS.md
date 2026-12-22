# Project Rules

- Follow the SDD workflow: `sdd-constitution` → `feature-spec` → `feature-implement` → `feature-validate` → `replan`.
- Write production code only inside `feature-implement`, once the active spec folder's `requirements.md` and `plan.md` are approved. While implementing, load only that folder and `specs/tech-stack.md`.
- Architecture and data rules live in `specs/tech-stack.md`.

## Conventions
- **Language / style:** <e.g. TypeScript strict mode, Ruff formatting>
- **Naming:** <e.g. kebab-case files, PascalCase components>
- **Error handling:** <e.g. fail fast at boundaries, typed errors>
- **Folder layout:** <e.g. `src/` for source, `tests/` for tests>
- **Docs / comments:** <e.g. docstrings (Python) or TSDoc (TypeScript) on public functions: purpose, inputs, outputs, errors. Inline comments only for the why.>

## Verification commands
| Command | Run from | Status |
|---|---|---|
| ... | ... | works / to configure |

## Git (defaults, edit freely)
- Never work on the default branch. Use `feat/<story>` or `docs/<name>`.
- Merge via PR if a remote exists, otherwise local merge, only after validation passes.
