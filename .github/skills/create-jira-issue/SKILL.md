---
name: create-jira-issue
description: Create a Jira issue (Bug or Task) in the QAP project from a bug report or test case file in outputs/, then return the issue key and link. Use when the user wants to log a bug in Jira, create a Jira ticket or task, or push QA results to Jira.
---

# Create Jira Issue

## Defaults
- Jira site: nguyendinhkha1998.atlassian.net
- Project key: QAP (QA Practice). Never use the sample project SAM1.

## Steps
1. Identify the source file in `outputs/` (ask the user to choose if unclear).
2. Decide the issue type: `Bug` for bug reports, `Task` for test case sets or follow-up work. If `Bug` is not available in the project, use `Task` and add the label `bug`.
3. Build the fields:
   - Summary: from the title, max 255 characters.
   - Description: the full body, keeping all sections (environment, steps, actual, expected).
   - Priority: map from the report (High/Medium/Low) if the project supports it.
   - Labels: `qa`, `ai-skill`.
4. Search the project for an existing issue with the same summary. If found, tell the user and stop.
5. Show the user the summary, type and project key, and ask for confirmation.
6. Create the issue using the Atlassian MCP Jira tools.
7. Return the issue key (e.g. QAP-1) and the link `https://nguyendinhkha1998.atlassian.net/browse/<KEY>`.

## Rules
- Always confirm with the user before creating a real issue.
- Never create duplicates.
- If a field or issue type does not exist in the project, use the closest one and tell the user.
- Never expose credentials in output or files.

## Expected output
The created issue key and link, plus a short summary of the fields used (type, priority, labels).