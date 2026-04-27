---
name: workflow-companion
description: Personal workflow management integrating Jira, Slack, and GitHub. Use for status checks, standup summaries, ticket updates, PR reviews, and Slack thread responses. Triggers on "status", "standup", "what needs attention", "my work", "workflow", "check slack", "check prs", "update jira".
---

# Workflow Companion

Unified workflow manager across Jira, Slack, and GitHub via MCP integrations.

## Configuration (hardcoded context)

| System | Identifier | Notes |
|--------|-----------|-------|
| Jira | Project `AIRD`, Release version `332527` | https://wix.atlassian.net/projects/AIRD/versions/332527 |
| Slack | Channel `C0AHJ014T8F` | Updates & questions channel |
| GitHub | Repo `wix-private/mm-n8n-serverless` | Main codebase |

## Input

`$ARGUMENTS` determines the sub-command. If empty or ambiguous, show the command menu and ask.

## Sub-Commands

Parse `$ARGUMENTS` to determine which workflow to run:

| Argument pattern | Action |
|-----------------|--------|
| `status` or empty | → **Full Status Dashboard** |
| `standup` | → **Standup Summary** |
| `jira` or `tickets` | → **Jira Focus** |
| `prs` or `pulls` or `github` | → **GitHub PR Focus** |
| `slack` or `threads` or `messages` | → **Slack Focus** |
| `update <target>` | → **Update Action** |
| `respond <target>` | → **Respond Action** |

---

## Workflow: Full Status Dashboard

Gather everything in parallel, then present a unified view.

### Step 1 — Parallel data fetch

Run ALL of the following MCP calls in parallel:

**Jira tickets assigned to me:**
Use `mcp__jira__jira__get-issues` with JQL:
```
project = AIRD AND fixVersion = 332527 AND assignee = currentUser() AND status != Done ORDER BY priority DESC, updated DESC
```

**Open GitHub PRs:**
Use `mcp__octocode__githubSearchPullRequests` to search for open PRs in `wix-private/mm-n8n-serverless` authored by the current user, plus PRs requesting my review.

**Slack recent messages:**
Use `mcp__slack__slack__get_channel_history` for channel `C0AHJ014T8F` with limit 30.

### Step 2 — Render dashboard

Present as a structured summary:

```
## Workflow Status Dashboard

### Jira Tickets (AIRD / v332527)
| Key | Summary | Status | Priority |
|-----|---------|--------|----------|
(sorted by priority, then status)

**Action needed:** X tickets in progress, Y blocked

### GitHub PRs
**My PRs:**
| PR | Title | Status | Reviews | CI |
|----|-------|--------|---------|-----|

**Review requests:**
| PR | Title | Author | Requested |
|----|-------|--------|-----------|

### Slack Attention Needed
(messages that mention me or are questions in threads I should respond to)
| Time | From | Message preview | Thread? |
|------|------|----------------|---------|
```

### Step 3 — Suggest actions

After the dashboard, suggest the top 3 most urgent actions based on:
1. Blocked Jira tickets
2. PRs waiting for my review
3. Unanswered Slack mentions/questions
4. Stale in-progress tickets (no update in 3+ days)

---

## Workflow: Standup Summary

Generate a ready-to-paste standup update.

### Step 1 — Fetch data (parallel)

Same as Full Status but also fetch:
- Jira tickets with `status CHANGED DURING (startOfDay(), now())` or `updated >= startOfDay()`
- Recent commits in the GitHub repo by me (last 24h)

### Step 2 — Generate standup

Format:

```
**Yesterday:**
- [AIRD-XXX] Completed/worked on <summary>
- Reviewed PR #XX (<title>)
- Responded to <slack thread topic>

**Today:**
- [AIRD-XXX] Continue <summary>
- [AIRD-XXX] Start <summary>

**Blockers:**
- [AIRD-XXX] Blocked on <reason> (if any)
```

### Step 3 — Offer to post

Ask: "Want me to post this standup to the Slack channel?"

If yes, use `mcp__slack__slack__post_message` to channel `C0AHJ014T8F`.

---

## Workflow: Jira Focus

Deep dive into Jira tickets.

### Step 1 — Fetch tickets

Use `mcp__jira__jira__get-issues` with JQL:
```
project = AIRD AND fixVersion = 332527 AND assignee = currentUser() ORDER BY status ASC, priority DESC
```

### Step 2 — Present with actions

Show full ticket details grouped by status (In Progress → To Do → Blocked).

For each ticket, offer inline actions:
- **Transition**: "Move AIRD-XXX to In Progress?" → use `mcp__jira__jira__transition-issue`
- **Comment**: "Add comment to AIRD-XXX?" → use `mcp__jira__jira__comment-on-issue`
- **Update**: "Update AIRD-XXX fields?" → use `mcp__jira__jira__update-issue`

### Step 3 — Batch actions

After presenting, ask if the user wants to perform any batch actions (e.g., "move all todo tickets to in progress").

---

## Workflow: GitHub PR Focus

### Step 1 — Fetch PRs

Use `mcp__octocode__githubSearchPullRequests` for:
1. Open PRs authored by me in `wix-private/mm-n8n-serverless`
2. Open PRs requesting my review in `wix-private/mm-n8n-serverless`

### Step 2 — Present with context

For each PR show: title, branch, CI status, review status, days open.

### Step 3 — Offer actions

- **Check CI**: Show latest check status
- **View changes**: Use `mcp__octocode__githubSearchCode` to inspect specific files
- **Merge ready?**: Summarize if PR has approvals + passing CI

---

## Workflow: Slack Focus

### Step 1 — Fetch channel history

Use `mcp__slack__slack__get_channel_history` for channel `C0AHJ014T8F`, limit 50.

### Step 2 — Identify attention items

Filter for:
- Messages that mention me (look for my user ID or name)
- Questions (messages ending with `?` or containing question words)
- Threads where I was mentioned but haven't replied
- Messages from the last 24h that seem to need a response

For threads needing attention, fetch replies with `mcp__slack__slack__get_thread_replies`.

### Step 3 — Present and offer responses

```
### Needs Response
| # | From | Topic | Thread replies | Last activity |
|---|------|-------|---------------|---------------|

### FYI (no action needed)
| From | Topic | Time |
|------|-------|------|
```

Ask which thread to respond to. When the user provides a response, use `mcp__slack__slack__reply_to_thread`.

---

## Workflow: Update Action

`$ARGUMENTS` format: `update <target> <details>`

Targets:
- `update jira AIRD-XXX status <status>` → transition issue
- `update jira AIRD-XXX comment <text>` → add comment
- `update slack <thread_ts> <message>` → reply to thread
- `update pr <number> comment <text>` → comment on PR

Use the appropriate MCP tool based on the target.

---

## Workflow: Respond Action

`$ARGUMENTS` format: `respond <number from slack focus list>`

1. Fetch the thread using `mcp__slack__slack__get_thread_replies` for the identified message
2. Show full thread context
3. Ask user what to respond
4. Post reply using `mcp__slack__slack__reply_to_thread` to channel `C0AHJ014T8F`

---

## Tool Reference

See the `tools/` directory for detailed documentation on each integration:

- [jira-ops.md](tools/jira-ops.md) — Jira query patterns and transition workflows
- [slack-ops.md](tools/slack-ops.md) — Slack channel monitoring and response patterns
- [github-ops.md](tools/github-ops.md) — GitHub PR discovery and review workflows
