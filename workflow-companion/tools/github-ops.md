# GitHub Operations

## Context

- **Repository**: `wix-private/mm-n8n-serverless`
- **Owner**: `wix-private`
- **Repo**: `mm-n8n-serverless`

## PR Discovery

### My open PRs

```
mcp__octocode__githubSearchPullRequests
  query: "is:open is:pr author:@me repo:wix-private/mm-n8n-serverless"
  reasoning: "Find my open PRs"
  researchGoal: "List open PRs authored by me"
  mainResearchGoal: "Workflow status check"
```

### PRs requesting my review

```
mcp__octocode__githubSearchPullRequests
  query: "is:open is:pr review-requested:@me repo:wix-private/mm-n8n-serverless"
  reasoning: "Find PRs needing my review"
  researchGoal: "List PRs where my review is requested"
  mainResearchGoal: "Workflow status check"
```

### Recently merged PRs (for standup)

```
mcp__octocode__githubSearchPullRequests
  query: "is:merged is:pr author:@me repo:wix-private/mm-n8n-serverless merged:>YYYY-MM-DD"
  reasoning: "Find recently merged PRs"
  researchGoal: "List PRs merged today/yesterday"
  mainResearchGoal: "Standup summary generation"
```

## Repository Exploration

### View repo structure
```
mcp__octocode__githubViewRepoStructure
  owner: wix-private
  repo: mm-n8n-serverless
```

### Search code
```
mcp__octocode__githubSearchCode
  query: "<search term> repo:wix-private/mm-n8n-serverless"
  reasoning: "Find relevant code"
  researchGoal: "<what we're looking for>"
  mainResearchGoal: "<broader goal>"
```

### View file content
```
mcp__octocode__githubGetFileContent
  owner: wix-private
  repo: mm-n8n-serverless
  path: <file path>
```

## PR Context for Jira Updates

When updating a Jira ticket about PR progress:
1. Fetch PR details via `githubSearchPullRequests`
2. Extract: title, status, review count, CI status
3. Format as Jira comment: "PR #XX: <title> - <status> (<reviews> reviews, CI: <status>)"

## PR Status Assessment

A PR is **merge-ready** when:
- Has required approvals (typically 1+)
- CI checks are passing
- No requested changes pending
- No merge conflicts

A PR **needs attention** when:
- Has been open 3+ days with no reviews
- Has failing CI
- Has requested changes not yet addressed
- Has merge conflicts
