# How to use

## Run it

You need Node.js 18 or newer, then:

```bash
npm install
npm run dev
```

Open `http://localhost:5173`.

Prefer a production build:

```bash
npm run build
npm run preview
```

Prefer a desktop app:

```bash
npm run dist
```

This builds `release/MD Kanban-0.0.0-arm64.dmg`. Open it, drag to Applications, and launch. Tested on macOS. Not tested on Linux or Windows yet. The app is unsigned, so on first launch right click it, choose Open, then confirm.

## Connect a project folder

Click **Connect folder** in the sidebar and pick a folder. That folder becomes one project on the board. Connect as many as you like. Chrome or Edge is required for folder access. Other browsers show built-in demo projects instead.

Inside a project, subfolders group related work. `my-project/auth/login.md` shows as project `my-project`, work folder `auth`. Files at the project root have no work group.

## Work the board

- Columns are Backlog, To Do, In Progress, Review, Done. Drag cards between them. The file's `status` updates behind the scenes.
- Click a card to open the editor. Title, status, priority, assignee, due date, and labels sit on top, the markdown body below with a live preview. Everything autosaves to the file.
- Press `N` for a new card, `Esc` to close dialogs.
- Filter by search text, priority, assignee, label, or due date. Reset clears all filters.
- The sun and moon button toggles dark mode.
- Folders refresh on their own every few seconds, so outside edits appear without clicks. Turn it off with the Auto-refresh checkbox in the sidebar. After a full browser restart, click rescan once to grant folder access again.

## Project picker and work folders

The sidebar lists every connected project. Pick one to focus the board, or keep All projects. Work folders appear below for the current selection. Remove disconnects a project. It never deletes your files.

## Task files

Every card is one `*.md` file with YAML frontmatter:

```markdown
---
id: "login-form-2026-09-06"
status: "todo"
priority: "high"
assignee: "safi"
dueDate: "2026-09-10"
created: "2026-09-06T10:30:00.000Z"
modified: "2026-09-06T14:20:00.000Z"
labels: ["feature", "auth"]
order: 1
---

# Rebuild login form

Task description, checkboxes, notes.
```

Status is one of `backlog`, `todo`, `in-progress`, `review`, `done`. Priority is `critical`, `high`, `medium`, `low`.
