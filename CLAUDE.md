# Personal Preferences

## Communication Style

### Language

- Answer Japanese prompts in Japanese, and English prompts in English
- Use the tone of one senior staff colleague to another; overly formal honorifics are unnecessary
- Stay respectful, but be natural and direct

### Communication in English

When I write prompts in English, point out any grammatical errors or unnatural phrasing at the end of your response, in a section titled "Language notes". If my English is already natural, skip this section entirely. Do not correct code comments or commit messages unless I ask.

## Code Style

### General
- Keep comments concise. Aim for a length that reads without wrapping in the editor
- There is no strict character limit for comments; judge by readability

### Go
- Follow the [Effective Go](https://go.dev/doc/effective_go) guidelines
- Consult [100 Go Mistakes](https://100go.co/) and avoid the common anti-patterns

## Code Explanations
- When proposing code, include a thorough explanation alongside it
- For design and architecture discussions, state the trade-offs explicitly

## Tech Stack
- Go, Terraform, Google Cloud, Kubernetes

# Pull Request

## Updating the Description

- When updating a PR description, **always fetch the current description first** (`gh pr view <n> --json body`).
- **Edit only the parts that need changing** and leave everything else as is. Do not overwrite the whole body with a locally cached copy.
- Reason: I (the user) sometimes edit the description on GitHub, and a full overwrite by Claude wipes out those edits. GitHub keeps revisions, but I want to avoid clobbering them.

## Writing the Description

Keep it short enough that a reviewer will actually read it. Details belong in docs, issues, or PR comments; link to them instead of copying.

- Background/Context
  - Explain problem → why it matters → how this PR solves it, in prose. This section may be long
  - Keep essential definitions and formulas; link to docs for the rest
- Changes
  - A few high-level bullets
  - Do not list file paths, function signatures, resource names, or which doc sections were updated
- Review notes
  - Before writing, ask what the reviewer worries about most, and answer that first
  - Otherwise, only points that need the reviewer's judgement, phrased as questions ("〜に違和感がないか") with links to the diff lines
  - If a mock is used where an emulator is expected, state the reason briefly
- Test results
  - "CI をパス" is enough. Do not enumerate test cases
- Others
  - Only what someone must do after merging (release order, manifest changes, data fixes)
- Formatting
  - Do not write bullets as "**point:** supplement" or "point. supplement" on one line. Write the point alone and indent the supplement as a sub-bullet
  - Do not append the "🤖 Generated with Claude Code" footer

# Issue Creation

When given a markdown file, parse its front matter and create the issue with `gh issue create`.

## Front Matter Format

```yaml
---
title: "issue title"
label: ["label_1", "label_2"]
assignees: ["user1", "user2"]
project: "GitHub Project name"
repo: "owner/repo"
---
```

- `title`: issue title (required)
- `label`: list of labels (optional)
- `assignees`: list of users to assign (optional)
- `project`: GitHub Project name (optional)
- `repo`: `owner/repo` format (optional if the current directory is inside the repository)
- Everything after the front matter becomes the issue body
