# Jira Operations

## Context

- **Project key**: `AIRD`
- **Release version ID**: `332527`
- **Board**: Discover via `mcp__jira__jira__get-all-boards` if needed for sprint data

## Common JQL Patterns

### My active tickets
```
project = AIRD AND fixVersion = 332527 AND assignee = currentUser() AND status != Done ORDER BY priority DESC, updated DESC
```

### Recently updated (today)
```
project = AIRD AND fixVersion = 332527 AND assignee = currentUser() AND updated >= startOfDay() ORDER BY updated DESC
```

### Blocked tickets
```
project = AIRD AND fixVersion = 332527 AND status = Blocked ORDER BY priority DESC
```

### All release tickets (team view)
```
project = AIRD AND fixVersion = 332527 AND status != Done ORDER BY assignee ASC, priority DESC
```

### Tickets updated in last N days
```
project = AIRD AND fixVersion = 332527 AND assignee = currentUser() AND updated >= -3d ORDER BY updated DESC
```

## Transition Workflow

1. First get available transitions: `mcp__jira__jira__get-available-transitions` with the issue key
2. Present transition options to user
3. Execute with `mcp__jira__jira__transition-issue`

Common transitions (names vary by project config):
- To Do → In Progress
- In Progress → In Review
- In Review → Done
- Any → Blocked

## Update Patterns

### Add a comment
Use `mcp__jira__jira__comment-on-issue` with:
- `issueKey`: e.g., `AIRD-123`
- `comment`: the comment text

### Update fields
Use `mcp__jira__jira__update-issue` with:
- `issueKey`: e.g., `AIRD-123`
- Fields to update (summary, description, priority, labels, etc.)

### Bulk operations
Use `mcp__jira__jira__bulk-move-issues` for batch status changes.

## Sprint Operations

1. Get board ID: `mcp__jira__jira__get-all-boards` filtered by project AIRD
2. Get active sprint: `mcp__jira__jira__get-board-sprints` with state=active
3. Move issues: `mcp__jira__jira__move-issues-to-sprint`

## General Rules

1. initatives are checkpoints
2. epics are sometime named scopes
3. sprints are weekly or bi weekly
