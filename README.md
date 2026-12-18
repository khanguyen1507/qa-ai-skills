# QA AI Skills

AI skills for automating QA tasks, built for GitHub Copilot (Agent mode) in VS Code.
Application under test: https://actp1.csc.edu.vn/

## Skills

| Skill | Purpose | Output |
|---|---|---|
| `create-test-case` | Generate positive, negative and boundary test cases from a feature description | `outputs/test-cases-login.md` |
| `create-bug` | Turn a raw defect description into a standard bug report | `outputs/bug-empty-password-login.md` |
| `create-github-issue` | Create a GitHub Issue from a bug report using GitHub CLI | Issue link |

Each skill lives in `.github/skills/<skill-name>/SKILL.md` and defines its name,
description, steps, rules and expected output.

## Requirements

- VS Code (latest version)
- GitHub Copilot and Copilot Chat extensions (Free plan), Agent mode
- Agent Skills enabled in VS Code settings
- GitHub CLI (`gh`), logged in via `gh auth login` (only for `create-github-issue`)

## How to use

1. Clone this repository and open it in VS Code.
2. Open Copilot Chat (`Ctrl+Alt+I`) and switch to **Agent** mode.
3. Run the example prompts below.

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
I just created in the outputs/ folder.
```

## Sample results

- Test cases: [`outputs/<tên-file-test-case>.md`](outputs/<tên-file-test-case>.md)
- Bug report: [`outputs/<tên-file-bug>.md`](outputs/<tên-file-bug>.md)
- GitHub Issue: <link issue của bạn>

## Screenshots


## Project structure

```
.github/skills/
  create-test-case/SKILL.md
  create-bug/SKILL.md
  create-github-issue/SKILL.md
outputs/
screenshots/
README.md
```
