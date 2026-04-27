# Milestone Manager — Bug Status Report

**Date:** 2026-04-16
**Release:** [Milestone Manager - Skills](https://wix.atlassian.net/projects/AIRD/versions/332527) (332527)
**Repo:** [mm-n8n-serverless](https://github.com/wix-private/mm-n8n-serverless)

---

## Done (10)

| Key | Priority | Summary | Created | Assignee | PR | Merged |
|-----|----------|---------|---------|----------|----|--------|
| [AIRD-689](https://wix.atlassian.net/browse/AIRD-689) | Highest | Jira sync drops sprint tasks + creates duplicates on re-sync | Mar 26 | Lior Shtaimberg | [#152](https://github.com/wix-private/mm-n8n-serverless/pull/152), [#179](https://github.com/wix-private/mm-n8n-serverless/pull/179) | Mar 29, Apr 15 |
| [AIRD-690](https://wix.atlassian.net/browse/AIRD-690) | Highest | Jira board and release setup broken on initial sync and re-sync | Mar 26 | Moshe Feuchtwanger | [#152](https://github.com/wix-private/mm-n8n-serverless/pull/152) | Mar 29 |
| [AIRD-691](https://wix.atlassian.net/browse/AIRD-691) | Highest | Google Doc milestone canvas has broken Jira links | Mar 26 | Moshe Feuchtwanger | [#152](https://github.com/wix-private/mm-n8n-serverless/pull/152) | Mar 29 |
| [AIRD-1000](https://wix.atlassian.net/browse/AIRD-1000) | Highest | Tasks float when pushing to existing release — version ID missing from response | Apr 12 | Moshe Feuchtwanger | [#172](https://github.com/wix-private/mm-n8n-serverless/pull/172) | Apr 12 |
| [AIRD-1002](https://wix.atlassian.net/browse/AIRD-1002) | Critical | Stale markdown sent to Google Doc — `generate-md` not called after Jira push | Apr 12 | Moshe Feuchtwanger | [#175](https://github.com/wix-private/mm-n8n-serverless/pull/175), [#180](https://github.com/wix-private/mm-n8n-serverless/pull/180) | — |
| [AIRD-746](https://wix.atlassian.net/browse/AIRD-746) | Major | Checkpoint ETA missing when `duedate` not fetched from Jira | Mar 29 | Moshe Feuchtwanger | [#163](https://github.com/wix-private/mm-n8n-serverless/pull/163) | Mar 30 |
| [AIRD-382](https://wix.atlassian.net/browse/AIRD-382) | Highest | Title duplication — "Milestone" suffix appended to generated title | Mar 17 | Moshe Feuchtwanger | — | — |
| [AIRD-381](https://wix.atlassian.net/browse/AIRD-381) | Highest | `.milestone-config.json` never auto-created on first use | Mar 17 | Lior Shtaimberg | — | — |
| [AIRD-380](https://wix.atlassian.net/browse/AIRD-380) | Highest | `google-doc-write.py` fails on first use — no code path for creating a new canvas doc | Mar 17 | Lior Shtaimberg | — | — |
| [AIRD-379](https://wix.atlassian.net/browse/AIRD-379) | Highest | Plugin scripts fail on Python 3.9 due to `dict \| None` union type syntax | Mar 17 | Moshe Feuchtwanger | — | — |

---

## In Progress (3)

| Key | Priority | Summary | Created | Assignee | PR |
|-----|----------|---------|---------|----------|----|
| [AIRD-747](https://wix.atlassian.net/browse/AIRD-747) | Blocker | `scope.highlights` and `otherEfforts` created as plain strings instead of `{title, description}` objects | Mar 30 | Moshe Feuchtwanger | [#167](https://github.com/wix-private/mm-n8n-serverless/pull/167) (open) |
| [AIRD-684](https://wix.atlassian.net/browse/AIRD-684) | Critical | Scope children (stories/tasks) created before parent epics — left unlinked | Mar 26 | Niv Doron | [#178](https://github.com/wix-private/mm-n8n-serverless/pull/178) (open) |
| [AIRD-378](https://wix.atlassian.net/browse/AIRD-378) | Critical | Sync from Google Doc and back to Google breaks Jira links | Mar 16 | Niv Doron | — |

---

## Backlog (3)

| Key | Priority | Summary | Created | Assignee | PR | Notes |
|-----|----------|---------|---------|----------|----|-------|
| [AIRD-733](https://wix.atlassian.net/browse/AIRD-733) | Major | `write_jira` creates duplicate release when version ID already supplied | Mar 29 | Lior Shtaimberg | [#172](https://github.com/wix-private/mm-n8n-serverless/pull/172) (merged Apr 12) | Fix merged — ticket not updated |
| [AIRD-732](https://wix.atlassian.net/browse/AIRD-732) | Medium | backlog-mining skill: `CLAUDE_SKILL_DIR` resolves to wrong path | Mar 29 | Unassigned | — | |
| [AIRD-352](https://wix.atlassian.net/browse/AIRD-352) | Medium | jira-write skill fails with `ModuleNotFoundError: No module named 'config'` | Feb 27 | Unassigned | — | |

---

## Summary

| Category | Count |
|----------|-------|
| Done | 10 |
| In Progress (PR open) | 3 |
| Backlog (no fix) | 2 |
| Backlog (fix merged, ticket stale) | 1 |
| **Total in release** | **16** |

**Note:** No bugs in this release have Jira parent issues — all are top-level Bug tickets. The release is not yet marked as released.
