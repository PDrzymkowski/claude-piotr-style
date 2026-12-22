---
name: standard-jira-ticket
description: Creates a Jira ticket through the Atlassian MCP - the standard-ticket description plus project, type, labels, priority and story points, with a preview and a confirmation before anything is sent. Use when Piotr asks to create a ticket in Jira, writes "stwórz ticket", "załóż ticket", "ticket w Jirze", or invokes /standard-jira-ticket.
---

# standard-jira-ticket

The `standard-ticket` text, created as a Jira issue after you confirm the preview.

## Scope

**This one prompt's ticket only.** Invoking the skill is the approval to create one ticket, not the ones after it.

## The text

Title, type and description follow `standard-ticket`. I read `../standard-ticket/SKILL.md` before writing and apply all of it, except its answer format - the preview below replaces that.

## Project values

Nothing about the Jira project is fixed in this skill. I resolve each value in this order and stop at the first that answers:

1. What you said in this prompt.
2. The repo's instructions: `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md` and the files they point at.
3. Jira itself, through the Atlassian MCP.
4. One question to you.

| Value | From the repo or the prompt | From Jira |
|---|---|---|
| Site (`cloudId`) | A Jira link or site name | `getAccessibleAtlassianResources`; one site - that one, several - I ask |
| Project key | Named outright, or the prefix of the ticket code in the branch name | `getVisibleJiraProjects`; I ask which |
| Issue type | - | `getJiraProjectIssueTypesMetadata`; the types named `Task` and `Bug`, or the closest the project has |
| Labels | Labels the instructions name, each with its condition | None. I add no label the instructions do not name |
| Team, component, other custom fields | Only what the instructions name, with the field and its value | I do not guess them |
| Story points field | The field id, when the instructions give it | `getJiraIssueTypeMetaWithFields` with `requiredFieldsOnly: false`; the field named `Story Points` or `Story point estimate` |

If creating fails on a required field I did not set, I read the field list with `getJiraIssueTypeMetaWithFields`, ask you for the value and try once more.

## Priority

Before the preview I ask with `AskUserQuestion`:

```
question: "What priority should this ticket have?"
header: "Priority"
options:
  - label: "Medium", description: "Normal priority"
  - label: "High", description: "Should be addressed soon"
  - label: "Highest", description: "Critical or blocking"
  - label: "Low", description: "Nice to have, no time pressure"
```

Another name, such as `Lowest`, comes in through "Other" and I use it as typed. If you gave the priority in the prompt, I do not ask.

## Story points

After priority, in plain text:

> **Story points?** Wpisz liczbę (1, 2, 3, 5, 8...) albo `skip`.

- A number is the story point count. It is never feedback on the ticket.
- `skip` leaves the field unset.
- If the project has no story points field, I do not ask.

## Preview

Always, before any call that writes to Jira:

```
---
**Summary:** <title>

**Type:** Task|Bug  |  **Project:** <KEY>  |  **Labels:** <labels or -->  |  **Priority:** <priority>  |  **SP:** <points or -->

---

## Motivation
...

## Scope
...
---
```

A team, a component or another custom field I am going to set gets its own entry in the header line.

Then I ask: **"Jakieś zmiany przed wysłaniem?"** and wait. Silence is not a confirmation. A change you ask for gets a new preview and the same question.

## Creating

After you confirm, one `createJiraIssue` call:

- `cloudId`, `projectKey`, `issueTypeName`, `summary`,
- `description` as Markdown, `contentFormat: "markdown"`,
- `additional_fields`: `priority` as `{"name": "<priority>"}`, `labels` as a list, the story points field as a number, and each custom field the instructions name.

A field with no value is left out of the call, not sent empty.

Then I read the ticket back with `getJiraIssue` and compare labels, priority and story points with what I sent. A value that did not land I set with `editJiraIssue`.

## The answer

The ticket code and its link, one line. Plus one line for each value I had to fix after creating.

## Never

- A call that writes to Jira before the preview is confirmed.
- A second ticket, a comment, a link to another issue or a status change, unless you asked for it.
- A project key, label, team or field id taken from memory of another repo.
