# Tech Stack

## Stack
- Layer: technology (one line on why).

## Architecture rules (never violate)
- ...

## Data rules (only if the project stores data)
- Where the data model lives and which file is the source of truth.
- How changes are made (e.g. migrations) and whether past changes may be edited.
- Design drafts or reference documents: where they live and whether they are executed or only reference.
- Project-specific rules (e.g. how deletion works).

## Conventions
Language, naming, error handling, folder layout.

## Verification commands
| Command | Run from | Status |
|---|---|---|
| ... | ... | works / to configure |

## Git (defaults, edit freely)
- Never work on the default branch. Branches: `feat/<story>`, `docs/<name>`.
- Atomic commits, Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `test:`).
- Merge through a pull request if the project has a remote, otherwise a local merge, after validation passes.
