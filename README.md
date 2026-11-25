# agent-kit

Reusable Spec-Driven Development kit with mentoring, for any project. Nothing here is project-specific.

- `global/AGENTS.md`: your personal global instructions (mentoring rules and "About me"). Never commit it to a project.
- `skills/`: `sdd-constitution`, `feature-spec`, `feature-implement`, `feature-validate`, `replan`. Each has its templates in `assets/`.

## Install (Linux, once per machine)

1. Put this folder at `~/agent-kit` and fill in "About me" in `global/AGENTS.md`. Optional: `cd ~/agent-kit && git init && git add . && git commit -m "chore: initial agent kit"`.
2. Check that these paths don't exist yet (each should say "No such file"):

```
ls ~/.gemini/config/skills ~/.config/opencode/skills ~/.config/opencode/AGENTS.md
```

3. Link everything. One link per item, nothing is copied:

```
ln -s ~/agent-kit/skills ~/.gemini/config/skills
ln -s ~/agent-kit/global/AGENTS.md ~/.gemini/AGENTS.md
mkdir -p ~/.config/opencode
ln -s ~/agent-kit/skills ~/.config/opencode/skills
ln -s ~/agent-kit/global/AGENTS.md ~/.config/opencode/AGENTS.md
```

4. Restart the IDE or agent.

If step 2 shows that something already exists, stop and look at it before linking. Back up any existing global `AGENTS.md`.

## Test

In a project that has its own `AGENTS.md`, ask each agent: "Recite your instructions" and "List your skills". You should see the mentor rules and all five skills.

## Notes per agent

- **Antigravity IDE:** global skills go in `~/.gemini/config/skills` (read by the app, CLI and IDE). Older versions used `~/.gemini/antigravity/skills`; if the IDE doesn't see your skills, check that folder too. A `GEMINI.md` in a project root takes precedence over `AGENTS.md`.
- **OpenCode:** a bug report says a global `AGENTS.md` can be ignored when a project `AGENTS.md` exists. If the mentor rules are missing, add the file to `instructions` in `~/.config/opencode/opencode.json`. The project template also carries a three-line mentoring minimum as a safety net.
- **Project-level skills (only if you ever want them):** `<project>/.agents/skills/`.

## Start a project

1. Make sure the project is a git repo (`git init`) with a first commit on the default branch. This is the only commit made directly there.
2. Open the agent in the project and say: "use the sdd-constitution skill".
3. Then, per story: `feature-spec` -> `feature-implement` -> `feature-validate` -> merge -> `replan`.

Project-specific rules (stack, data rules, commands, git conventions) live in each project's `specs/tech-stack.md`, never in these skills.
