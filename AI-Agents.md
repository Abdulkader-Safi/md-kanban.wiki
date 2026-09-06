# AI agents

MD Kanban is built for agents. Tasks are plain markdown files, so any agent that can read and write files can manage your board. You watch the board while the agent works.

## Give your agent the skill

The repo ships an agent skill at `skills/md-kanban/SKILL.md`. It teaches OpenCode, Claude Code, and other agents the folder layout, the file format, and the allowed operations: read, add, update, move, delete.

Point your agent at it once per session, for example:

- "Read `skills/md-kanban/SKILL.md` in the MD Kanban repo, then check the status of my website-redesign project."
- "Follow the md-kanban skill. Break this feature into tracked tasks."

There is also a short `AGENTS.md` in the repo root with the same rules for agents that pick up repo instructions on their own.

## How the workflow runs

1. You or the agent create task files, one per task, in the right project and work subfolder.
2. The agent implements the work, then updates the same files: checkboxes ticked, `status` moved, `modified` refreshed.
3. The board picks up the changes on its own. You see cards move from To Do to Done without touching anything.

## Useful prompts

Track new work:

> Follow the md-kanban skill. Plan the password reset feature for my website-redesign project under an `auth` work folder. Confirm the task list before creating files.

Check what is going on:

> Follow the md-kanban skill. What is the status of my projects? What got done today and what is overdue?

Work a task:

> Follow the md-kanban skill. Take the top `todo` card in website-redesign/auth, implement it, and move it across the board as you go.

## Rules agents must respect

- Keep all frontmatter keys when editing. Refresh `modified` every time.
- Moving a card means changing `status` only.
- New files are named `<slug>-YYYY-MM-DD.md` and go last in their column.
- Delete a file only when the user explicitly asks.
- Confirm before creating more than three files at once.
