---
name: mise
description: Manage tasks, subtasks, projects, project documents, and team status in Mise. Use when the user asks about work in Mise or shares a mise.work task link.
---

# Mise

The Mise MCP tools act as the signed-in user. Use IDs from Mise links, tool results, or the current conversation. Never invent IDs.

## Find the right work

- For a `https://mise.work/task/<taskId>` link, pass its ID to `get_task`. Include the task link when reporting results.
- For a task named by title, use `search_tasks` with a nonempty keyword. Narrow by project or assignee if known. Resolve ambiguous matches before writing.
- Use `list_my_tasks` for the user's assignments. It shows open tasks due today first, then groups the rest by project. Use `get_team_overview` for team workload.
- Use `list_projects` to resolve a project name and `list_project_tasks` for its board without a search keyword. Use `list_team_members` to resolve assignees and mentions.
- Use `get_project_context` for project documents and their IDs, task summaries, and recent Slack, GitHub, and Figma activity. Use `read_url` for a public web page the user wants you to read.

## Status and dates

- Use lowercase `todo`, `progress`, `review`, and `done`. A task update takes a single status, such as `{"status":"review"}`. Filters on `list_my_tasks`, `list_project_tasks`, and `search_tasks` take an array, such as `{"status":["progress","review"]}`.
- Pass `dueDate` as a calendar date in `YYYY-MM-DD` format. Use the organization's time zone to interpret "today" and overdue work. Keep date-only values unchanged across time zones.
- Tasks completed before today are archived by default. For history or overall output, set `includeArchived` to `true` on `list_my_tasks`, `list_project_tasks`, or `get_project_context`.

## Change tasks

- Use `manage_task` to create, update, comment, archive, or delete. Creation needs a title and `projectId`. Omitting `assigneeId` on creation assigns the task to the signed-in user.
- On update, send only the requested fields. Use `"none"` to clear `assigneeId` or `dueDate`. To finish a task, update its status to `done`. Archive marks it done and backdates completion to remove it from the active board immediately.
- For comments, use `@[Name](userId)` when the user wants to notify a teammate.
- Call `get_task` for comments and before changing an existing subtask. It returns each `subtaskId` and completion state. Use `manage_subtask` to add, update, toggle, or remove. Toggle only when the current state differs from the requested state.
- Use `batch_update_tasks` for field updates across tasks and `batch_manage_subtasks` for multiple operations on one parent task. Both can partially succeed. Check each result and avoid replaying successful operations, especially toggles.
- Confirm before permanent deletion. Check the server's response before reporting success.

## Change projects

- Use `manage_project` to create, update, archive, or unarchive. Project updates require the project creator or an organization admin.
- To change individual links, set `action` to `update` and pass arrays in the appropriate fields.
  - For GitHub, use `addGithubRepoUrls` or `removeGithubRepoUrls` with URLs or `owner/repo` names.
  - For Figma, use `addFigmaFileKeys` or `removeFigmaFileKeys` with file URLs or keys. Preserve a supplied `node-id` to pin the canvas.
- Only send `githubRepoUrls` or `figmaFileKeys` when replacing the entire corresponding list. An empty array unlinks everything in that list. Use `slackChannelId` to bind a Slack channel or an empty string to unlink it.
- Use `manage_project_document` with `projectId` and a title to create a document. Use the `documentId` from `get_project_context` to update or delete an existing document.
