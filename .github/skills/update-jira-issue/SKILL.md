---
name: update-jira-issue
description: Update an existing Jira issue by key, such as moving it to another status (In Progress, Done), adding a comment with test results, or changing priority or assignee. Use when the user wants to update a Jira task or bug, change its status, or add a comment.
---

# Update Jira Issue

## Defaults
- Jira site: nguyendinhkha1998.atlassian.net
- Project key: QAP

## Steps
1. Get the issue key (e.g. QAP-1) from the user. Ask if missing.
2. Read the current issue (summary, status, priority, assignee) and show it to the user.
3. Determine what to change: status transition, comment, priority, or assignee.
4. Confirm the change with the user.
5. Apply it using the Atlassian MCP Jira tools (transition the status, or add the comment).
6. Read the issue again and report the before and after values with the issue link.

## Rules
- Only change the fields the user asked for.
- Always confirm before modifying.
- If the requested status is not available, list the available transitions and ask the user to choose.
- Never expose credentials.

## Expected output
A before/after summary of the issue and its link.