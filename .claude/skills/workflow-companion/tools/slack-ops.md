# Slack Operations

## Context

- **Channel ID**: `C0AHJ014T8F`
- **Channel URL**: https://wix.slack.com/archives/C0AHJ014T8F

## Monitoring Flow

### 1. Fetch recent messages

```
mcp__slack__slack__get_channel_history
  channel: C0AHJ014T8F
  limit: 30-50
```

### 2. Identify my user ID

First time, resolve my user ID:
```
mcp__slack__slack__get_users (search for my name)
```
or
```
mcp__slack__slack__find-user-id-by-email (if email known)
```

Cache this for subsequent calls in the same session.

### 3. Filter for attention items

From the channel history, identify:

**Direct mentions**: Messages containing `<@MY_USER_ID>`
**Questions**: Messages ending with `?` or starting with "does anyone", "can someone", "who", "when", "how"
**Thread activity**: Messages with `thread_ts` where I'm mentioned in the thread

### 4. Fetch thread context

For each attention item that's a thread:
```
mcp__slack__slack__get_thread_replies
  channel: C0AHJ014T8F
  thread_ts: <message timestamp>
```

## Response Actions

### Reply to a thread
```
mcp__slack__slack__reply_to_thread
  channel: C0AHJ014T8F
  thread_ts: <original message timestamp>
  text: <response>
```

### Post a new message (e.g., standup)
```
mcp__slack__slack__post_message
  channel: C0AHJ014T8F
  text: <message content>
```

### React to a message
```
mcp__slack__slack__add_reaction
  channel: C0AHJ014T8F
  timestamp: <message timestamp>
  reaction: <emoji name without colons>
```

## Message Formatting

Slack supports mrkdwn format:
- Bold: `*text*`
- Italic: `_text_`
- Code: `` `code` ``
- Code block: ` ```code``` `
- Link: `<url|display text>`
- Mention: `<@USER_ID>`
- Channel: `<#CHANNEL_ID>`
- Bullet list: lines starting with `- ` or `* `

## Standup Template

```
*Daily Standup Update*

*Yesterday:*
- [AIRD-XXX] <summary>
- Reviewed PR #XX

*Today:*
- [AIRD-XXX] <summary>

*Blockers:*
- None / <blocker details>
```
