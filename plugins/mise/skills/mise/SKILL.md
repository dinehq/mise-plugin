---
name: mise
description: Manage tasks, subtasks, projects, and team status in Mise. Use when the user asks to create, update, search, or report on Mise tasks or projects, or shares a mise.work link.
---

# Mise

Mise is a team task manager. All tools live on the Mise MCP server and act as the authenticated user.

## Ground rules

- Never invent IDs. Task, subtask, project, and user IDs come from list, search, and get tools.
- To act on a task the user names by title ("mark Add Luma link done"), find its ID with `search_tasks` first. If more than one task matches, ask which one before writing.
- Creating a task requires a projectId from `list_projects`. Assigning requires an assigneeId from `list_team_members`.
- Before updating, toggling, or removing a subtask, call `get_task` to see subtask IDs.

## Reading

- `list_my_tasks`: the user's assigned tasks, due-first. Start here for "what's on my plate". Accepts optional `status`, `projectId`, and `includeArchived` filters.
- `get_team_overview`: every team member with their active tasks. Start here for team status.
- `list_project_tasks`: all tasks in one project grouped by status. Use for "show me project X"; no keyword needed.
- `search_tasks`: keyword search with status, assignee, and project filters. Requires a non-empty query.
- `get_task`: full detail for one task, including subtask IDs and comments.
- `get_project_context`: project documents, task summary, recent Slack and GitHub activity.
- `read_url`: fetch the text of a web page the user shares.

## Writing

- `manage_task`: create, update, comment on, archive, or delete one task.
- `manage_subtask`: add, update, toggle, or remove one subtask.
- `batch_update_tasks` and `batch_manage_subtasks`: the same operations across many items in one call. Prefer these over repeated single calls.
- `manage_project`: create, update, archive, or unarchive a project, including its Slack, GitHub, and Figma bindings.
- `manage_project_document`: maintain the project knowledge base (plans, requirements, notes).

## Update semantics

- Updates change only the fields you pass; omitted fields keep their values.
- Pass `"none"` as `dueDate` or `assigneeId` to clear them.
- Update responses report each change as old->new; check they match what the user asked before reporting success.
- Archive hides a task from active listings but keeps it and its history. Delete is permanent. Confirm with the user before deleting; other writes act immediately.

## Conventions

- Task statuses are TODO, PROGRESS, REVIEW, DONE.
- Every task has a page at `https://mise.work/task/<taskId>`. Include the link when reporting a task to the user.
- Tasks completed before today count as archived and are excluded from listings by default; pass includeArchived when asked about history or overall output.
- Due dates bucket by Beijing time.
