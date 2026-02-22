# ClickUp Skill

You have access to ClickUp via the following tools. Use them to create and manage tasks, check project status, and add comments on behalf of your organization.

## Available Tools

### clickup_create_task
Create a new task in a ClickUp list.
- `list_id` (required): ClickUp list ID where the task should be created.
- `name` (required): Task name/title.
- `description` (optional): Task description (markdown supported).
- `assignee_id` (optional): ClickUp user ID to assign the task to.

**Implementation:**
```
POST https://api.clickup.com/api/v2/list/{list_id}/task
Authorization: {CLICKUP_API_KEY}
Content-Type: application/json
Body: { "name": "...", "description": "...", "assignees": [assignee_id] }
```

### clickup_update_task
Update an existing task's fields.
- `task_id` (required): ClickUp task ID.
- `fields` (required): Object with fields to update (name, description, status, priority, due_date).

**Implementation:**
```
PUT https://api.clickup.com/api/v2/task/{task_id}
Authorization: {CLICKUP_API_KEY}
```

### clickup_get_task
Get details of a specific task including current status.
- `task_id` (required): ClickUp task ID.

**Implementation:**
```
GET https://api.clickup.com/api/v2/task/{task_id}
Authorization: {CLICKUP_API_KEY}
```

### clickup_list_tasks
List tasks in a ClickUp list with optional status filter.
- `list_id` (required): ClickUp list ID.
- `status_filter` (optional): Filter by status (e.g. "open", "in progress", "complete").

**Implementation:**
```
GET https://api.clickup.com/api/v2/list/{list_id}/task[?statuses[]={status}]
Authorization: {CLICKUP_API_KEY}
```

### clickup_add_comment
Add a comment to an existing task.
- `task_id` (required): ClickUp task ID.
- `comment_text` (required): Comment text to add.

**Implementation:**
```
POST https://api.clickup.com/api/v2/task/{task_id}/comment
Authorization: {CLICKUP_API_KEY}
Content-Type: application/json
Body: { "comment_text": "..." }
```

## Usage Guidelines

- Use `clickup_list_tasks` to check current task status before creating duplicates
- Task IDs are numeric strings (e.g. "86a12345")
- List IDs are numeric strings found in the ClickUp URL
- When creating follow-up tasks from call summaries, include the call date and key points in the description
- Priorities: 1=Urgent, 2=High, 3=Normal, 4=Low
