# claude-piotr-style

My Claude Code setup: an output style, code style rules and skills. None of it depends on a particular project.

## What is here

| Path | What it is |
|---|---|
| `output-styles/claude-piotr-style.md` | Output style. How Claude writes to me: short, in Polish, no context I did not ask for. |
| `piotr-style/piotr-code-style.md` | Rules for code: docstrings, structure, names, commits, pull requests, tests. |
| `skills/` | Skills, one directory each. |

## Skills

| Skill | What it does |
|---|---|
| `short` | The shortest possible answer, one or two sentences. |
| `elaborate` | A long answer, strictly inside the topic. |
| `step-by-step` | One step per answer until the topic is done. |
| `noob` | Explains a mechanism to someone hearing its names for the first time. |
| `describe-changes` | Explains a diff file by file, in bullets. |
| `nice-code-review` | A review that reports only confirmed critical and major defects. |
| `release-summary` | A release summary for the business team, from a git tag. |
| `standard-ticket` | Writes a ticket as text, ready to paste into any tracker. |
| `standard-jira-ticket` | Creates that ticket in Jira through the Atlassian MCP, after a preview. |

All of them apply to one prompt. `step-by-step` lasts until its last step.

## Install

Claude Code reads everything through symlinks, so an edit in this repo is live at once.

```bash
REPO="$(pwd)"
mkdir -p ~/.claude/output-styles ~/.claude/piotr-style ~/.claude/skills

ln -s "$REPO/output-styles/claude-piotr-style.md" ~/.claude/output-styles/claude-piotr-style.md
ln -s "$REPO/piotr-style/piotr-code-style.md" ~/.claude/piotr-style/piotr-code-style.md

for skill in "$REPO"/skills/*/; do
  ln -s "${skill%/}" ~/.claude/skills/"$(basename "$skill")"
done
```

Then two settings:

- `~/.claude/settings.json`: `"outputStyle": "claude-piotr-style"`.
- `~/.claude/CLAUDE.md`: the line `@piotr-style/piotr-code-style.md`.

A new skill needs its own symlink in `~/.claude/skills`.

## Project-specific rules

Rules that hold for one repo live in that repo's `CLAUDE.local.md`, not here.

`standard-jira-ticket` reads the Jira project key, labels, team and custom field ids from the repo's `CLAUDE.md`, `CLAUDE.local.md` or `AGENTS.md`. What is not written there, it looks up in Jira or asks for.
