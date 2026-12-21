# QA AI Skills

AI skills that automate common QA tasks, built for GitHub Copilot (Agent mode) in VS Code.

- Application under test: https://actp1.csc.edu.vn/
- Jira project: QA Practice (`QAP`) at https://nguyendinhkha1998.atlassian.net
- GitHub issues: https://github.com/khanguyen1507/qa-ai-skills/issues

## Skills

| Skill | Purpose | Output |
|---|---|---|
| `create-test-case` | Generate positive, negative and boundary test cases from a feature description | `outputs/test-cases-<feature>.md` |
| `create-bug` | Turn a raw defect description into a standard bug report | `outputs/bug-<short-name>.md` |
| `create-github-issue` | Create a GitHub Issue from a bug report using GitHub CLI | GitHub issue link |
| `create-jira-issue` | Create a Jira Bug or Task in project QAP from a bug report or test case file | Jira issue key and link |
| `update-jira-issue` | Change status, add comments or update fields of an existing Jira issue | Before/after summary |

Each skill lives in `.github/skills/<skill-name>/SKILL.md` and defines its name,
description, steps, rules and expected output.

## Workflow

```
create-test-case -> run tests -> create-bug -> create-github-issue
                                           \-> create-jira-issue -> update-jira-issue
```

## Requirements

- VS Code (latest) with GitHub Copilot and Copilot Chat (Free plan), Agent mode
- Agent Skills enabled in VS Code
- GitHub CLI (`gh`), logged in with `gh auth login` (for `create-github-issue`)
- Atlassian MCP server configured in `.vscode/mcp.json`
  (`https://mcp.atlassian.com/v2/mcp`), signed in with an Atlassian account (for the Jira skills)

No credentials or tokens are stored in this repository.

## How to use

1. Clone this repository and open it in VS Code.
2. Open Copilot Chat (`Ctrl+Alt+I`) and switch to **Agent** mode.
3. Start the Atlassian MCP server (`MCP: List Servers` -> `atlassian` -> Start) and sign in.
4. Run the example prompts below.

### Example prompts

**create-test-case**
```
Use the create-test-case skill to write test cases for the login feature
of https://actp1.csc.edu.vn/. Write the output in English.
```

**create-bug**
```
Use the create-bug skill: on https://actp1.csc.edu.vn/, enter a valid username,
leave the password empty, and click Login. The page goes blank and no error
message is displayed. Environment: Chrome, Windows 11.
```

**create-github-issue**
```
Use the create-github-issue skill to create an issue from the bug report
in the outputs/ folder.
```

**create-jira-issue**
```
Use the create-jira-issue skill to create a Jira Bug in project QAP
from outputs/bug-empty-password-login.md
```

**update-jira-issue**
```
Use the update-jira-issue skill to move QAP-4 to In Progress
and add a comment: "Retested on Chrome, issue still reproducible."
```

## Sample results

- Test cases: [`outputs/test-cases-login.md`](outputs/test-cases-login.md)
- Bug report: [`outputs/bug-empty-password-logi.md`](outputs/bug-empty-password-logi.md)
- GitHub Issue: bug-empty-password-login
- Jira issues created by the skills: QAP-4, QAP-5 (<link Jira, ví dụ https://nguyendinhkha1998.atlassian.net/browse/QAP-4>)

## Screenshots

**Skills recognized by Copilot**

![Skills recognized](screenshots/01-skills-recognized.png)

**create-test-case running in VS Code**

![create-test-case](screenshots/02-create-test-case-run.png)

**create-bug running in VS Code**

![create-bug](screenshots/03-create-bug-run.png)

**GitHub Issue created by create-github-issue**

![GitHub issue](screenshots/04-github-issue.png)

**Jira items created by the skills**

![Jira list](screenshots/05-jira-list.png)

**Jira bug detail**

![Jira bug detail](screenshots/06-jira-bug-detail.png)

**Jira item updated by update-jira-issue**

![Jira updated](screenshots/07-jira-updated.png)

## Project structure

```
.github/skills/
  create-test-case/SKILL.md
  create-bug/SKILL.md
  create-github-issue/SKILL.md
  create-jira-issue/SKILL.md
  update-jira-issue/SKILL.md
.vscode/mcp.json
outputs/
screenshots/
README.md
```

## Notes

AI output should always be reviewed by a QA engineer before use. The skills ask for
confirmation before creating or modifying real issues.
