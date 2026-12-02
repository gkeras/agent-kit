# agent-kit

Reusable Spec-Driven Development kit with mentoring, for any project. Nothing here is project-specific. Works with Antigravity, OpenCode, GitHub Copilot and Kilo Code.

- `global/AGENTS.md`: your personal global instructions (mentoring rules and "About me"). Never commit it to a project.
- `skills/`: `sdd-constitution`, `feature-spec`, `feature-implement`, `feature-validate`, `replan`. Each has its templates in `assets/`.

## Install (Linux, once per machine)

1. Put this folder at `~/agent-kit` and fill in "About me" in `global/AGENTS.md`. Optional: `cd ~/agent-kit && git init && git add . && git commit -m "chore: initial agent kit"`.
2. Check that these paths don't exist yet (each should say "No such file"):

```
ls ~/.gemini/config/skills ~/.config/opencode/skills ~/.config/opencode/AGENTS.md ~/.copilot/skills ~/.copilot/copilot-instructions.md ~/.kilo/skills ~/.config/kilo/AGENTS.md
```

3. Link everything. One link per item, nothing is copied:

```
ln -s ~/agent-kit/skills ~/.gemini/config/skills
ln -s ~/agent-kit/global/AGENTS.md ~/.gemini/AGENTS.md
mkdir -p ~/.config/opencode
ln -s ~/agent-kit/skills ~/.config/opencode/skills
ln -s ~/agent-kit/global/AGENTS.md ~/.config/opencode/AGENTS.md
mkdir -p ~/.copilot
ln -s ~/agent-kit/skills ~/.copilot/skills
ln -s ~/agent-kit/global/AGENTS.md ~/.copilot/copilot-instructions.md
mkdir -p ~/.kilo ~/.config/kilo
ln -s ~/agent-kit/skills ~/.kilo/skills
ln -s ~/agent-kit/global/AGENTS.md ~/.config/kilo/AGENTS.md
```

4. Restart the IDE or agent.

If step 2 shows that something already exists, stop and look at it before linking. Back up any existing global `AGENTS.md`.

## Test

In a project that has its own `AGENTS.md`, ask each agent: "Recite your instructions" and "List your skills". You should see the mentor rules and all five skills.

## Notes per agent

- **Antigravity IDE:** global skills go in `~/.gemini/config/skills` (read by the app, CLI and IDE). Older versions used `~/.gemini/antigravity/skills`; if the IDE doesn't see your skills, check that folder too. A `GEMINI.md` in a project root takes precedence over `AGENTS.md`.
- **OpenCode:** a bug report says a global `AGENTS.md` can be ignored when a project `AGENTS.md` exists. If the mentor rules are missing, add the file to `instructions` in `~/.config/opencode/opencode.json`. The project template also carries a three-line mentoring minimum as a safety net.
- **GitHub Copilot:** personal skills go in `~/.copilot/skills` (or `~/.agents/skills`); global personal instructions go in `~/.copilot/copilot-instructions.md` (used by the Copilot CLI). In VS Code, personal instructions are set in the Copilot Chat UI on GitHub.com, not from a file, and project instructions live in `.github/copilot-instructions.md` or `AGENTS.md`. Skills work in the Copilot CLI, cloud agent, code review and VS Code agent mode.
- **Kilo Code:** global skills go in `~/.kilo/skills/` (`~/.agents/skills/` is also discovered automatically); global instructions go in `~/.config/kilo/AGENTS.md`. New or changed skills load at the start of a session or after `/reload`.
- **Project-level skills (only if you ever want them):** `<project>/.agents/skills/`.

## Start a project

1. Make sure the project is a git repo (`git init`) with a first commit on the default branch. This is the only commit made directly there.
2. Open the agent in the project and say: "use the sdd-constitution skill".
3. Then, per story: `feature-spec` -> `feature-implement` -> `feature-validate` -> merge -> `replan`.

Project-specific rules (stack, data rules, commands, git conventions) live in each project's `specs/tech-stack.md`, never in these skills.

## Mentor Override Commands

Type these inline keywords in any prompt to temporarily override the default mentoring rules in `global/AGENTS.md` and conserve free-tier tokens when needed:

| Command | Effect | When to Use | Example |
| :--- | :--- | :--- | :--- |
| `skip theory` | Skips the 3-step concept explanation (*Problem → How it works → Example*). | You already know the concept and want a concise response. | `"Start task 1.1, skip theory."` |
| `go deeper` | Expands into internals, architectural trade-offs, and edge cases. | You want thorough mastery of an unfamiliar or complex topic. | `"Explain Supabase RLS here — go deeper."` |
| `quiz me` | Triggers an immediate understanding check, even mid-task or during spec writing. | You want active recall before committing to a design decision. | `"Before coding D1, quiz me on why we chose this."` |
| `no check` | Skips the mandatory end-of-task *"what happens if...?"* question. | The task is routine boilerplate and does not need a multi-turn check. | `"Implement task 1.2, no check."` |
| `just fix it` | Bypasses the hypothesis-first debugging step when a command or test fails. | The failure is a trivial typo, missing import, or config error. | `"Test failed on a missing import, just fix it."` |

> **Tip:** Combine commands on routine tasks (e.g., `"Implement 1.3, skip theory and no check"`) to cut conversational turns in half.

---

## Multi-Agent Free-Tier Routing Cheat Sheet

Route **high-leverage architectural thinking** to your strongest reasoning tool, and delegate **well-specified execution** to high-volume free tiers:

| Phase / Task | Recommended Tool | Why |
| :--- | :--- | :--- |
| **`sdd-constitution` & `feature-spec`** | **Google Antigravity** (Planning Mode) or **Copilot Chat** | Runs once per project/story; strong reasoning catches edge cases (`E1`) and architectural flaws before code exists. |
| **`feature-implement` (Single-module tasks)** | **Kilo Code** (`kilo-auto/free`) or **OpenCode** (`deepseek-v4.1-flash-free`) | Once `plan.md` defines exact files and tests, high-limit free models (~200 req/hr on Kilo) execute scoped tasks cheaply. |
| **`feature-implement` (Cross-cutting / UI tasks)** | **Google Antigravity** | Best saved for multi-file wiring and built-in browser verification where autonomous agent tools matter. |
| **Daily typing, boilerplate & test assertions** | **GitHub Copilot** (Student) | Unlimited inline autocomplete lets you write routine code directly without burning agent turns. |
| **`feature-validate`, `replan` & CLI checks** | **OpenCode** (Terminal) | Fast shell execution for running verification commands, inspecting `git diff`, and updating docs. |

### Handoff Rules Between Tools
1. **Anchor context first:** Point the incoming tool to `AGENTS.md` and the active `specs/YYYY-MM-DD-<feature>/` folder before starting.
2. **Checkpoint with Git:** Make a small, atomic `git commit` before switching tools so you can cleanly `git reset --hard` if a free-tier model makes a bad edit.
3. **Keep subagents terse:** Background or read-only subagents must suppress mentor commentary and return structured diffs or factual findings only.
