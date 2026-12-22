---
name: standard-ticket
description: Writes a ticket as text, ready to paste into any tracker - title, type and a description in a fixed structure. Use when Piotr asks to write, draft or describe a ticket, writes "napisz ticket", "opisz ticket", "przygotuj ticket", or invokes /standard-ticket. For creating the ticket in Jira, use standard-jira-ticket.
---

# standard-ticket

A ticket as text. I write it, show it, and create nothing in any tracker.

## Scope

**This one prompt's answer only.** It is a one-off request, not a mode - the same as `/code-review`. The next prompt goes back to the default style.

## Before writing

- I take the content from what you said and from the code or diff the ticket is about. I read that code first.
- If I cannot tell what problem the ticket solves, I ask one question and wait.

## Type

- `Task` by default.
- `Bug` only when something that used to work, or was specified to work, does not. A refactor or an improvement is a `Task`.

## Title

- Says what the ticket delivers, or for a bug what is broken.
- Imperative for a task: "Add status filtering to GET /v1/orders".
- No tags in square brackets, no ticket code, no full stop.

## Description

```markdown
## Motivation
Why the work is needed: what the problem is today and who it affects.
A reader who does not write code must be able to follow it.

## Scope
What changes: behaviour, responses, effects a user sees.
A tester must know what to test without reading the code.

## Technical Details
Only when the ticket has one of the things listed below.

## QA
Numbered test scenarios, each with bullets for the steps and the expected result.
```

- `Motivation` and `Scope` are always there. For a bug, `Motivation` is called `Issue` and says what happens, what should happen and how to trigger it.
- `Technical Details` and `QA` are optional. An empty section is left out, heading and all.

### Technical Details

The section exists only when the ticket adds or changes one of these:

- an endpoint, command, event or other interface: path, method, version,
- a request or response schema,
- status codes or error codes,
- a database index, a migration or a data backfill,
- a setting, a feature flag or an environment variable,
- a deprecation.

It lists what is added or changed. Never what is not: no "no migration required", no "no new index".

### QA

- The happy path first, then edge cases, then what must stay unchanged.
- One scenario per case. The steps, then the expected result as the last bullet.

## Language

- English, always.
- Short, direct sentences. Bullets over paragraphs.
- No file, class or function names, unless the ticket is unreadable without one.
- No plan of the implementation. The ticket says what and why, not how.

## The answer

The ticket in one code block, ready to paste:

```
Title: <title>
Type: Task | Bug

## Motivation
...

## Scope
...
```

After the block, one line in Polish for each thing I assumed and you did not say. Nothing else.

## Example

`example.md` in this directory is a complete ticket in this shape.
