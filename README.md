# agent-kit

Reusable Spec-Driven Development kit with mentoring, for any project. Nothing here is project-specific.

- `global/AGENTS.md`: your personal global instructions (mentoring behavior and "About me"). Loaded automatically by your agents once linked. Never commit it to a project.
- `skills/`: `sdd-constitution`, `feature-spec`, `feature-implement`, `feature-validate`, `replan`. Each has its templates in `assets/` and works on its own.

## Install once per machine (Linux)

1. Fill in the "About me" lines in `global/AGENTS.md`.
2. Back up any global instruction files you already have: `~/.gemini/AGENTS.md` and `~/.config/opencode/AGENTS.md`. The links below replace them.
3. Run:

```
cp -r agent-kit ~/agent-kit
cd ~/agent-kit && git init && git add . && git commit -m "chore: initial agent kit"

# global instructions (always loaded)
mkdir -p ~/.config/opencode ~/.gemini
ln -sfn ~/agent-kit/global/AGENTS.md ~/.config/opencode/AGENTS.md
ln -sfn ~/agent-kit/global/AGENTS.md ~/.gemini/AGENTS.md

# skills
mkdir -p ~/.config/opencode/skills ~/.gemini/antigravity/skills
for s in ~/agent-kit/skills/*; do
  n=$(basename "$s")
  ln -sfn "$s" ~/.config/opencode/skills/"$n"
  ln -sfn "$s" ~/.gemini/antigravity/skills/"$n"
done
```

4. Restart the IDE or agent.

## Test it

In a project that already has its own `AGENTS.md`, ask each agent: "Recite your instructions" and "List your skills". You should see the mentor rules and all five skills.

OpenCode note: a bug report says a global `AGENTS.md` can be ignored when a project `AGENTS.md` exists. If the mentor rules are missing in OpenCode, add the file to `instructions` in `~/.config/opencode/opencode.json`. The project template also carries a three-line mentoring minimum as a safety net.

## Start a project

1. Make sure the project is a git repo (`git init`) with a first commit on the default branch. This is the only commit made directly there.
2. Open the agent in the project and say: "use the sdd-constitution skill".
3. Then, per story: `feature-spec` -> `feature-implement` -> `feature-validate` -> merge -> `replan`.

Project-specific rules (stack, data rules, commands, git conventions) live in each project's `specs/tech-stack.md`, never in these skills.
