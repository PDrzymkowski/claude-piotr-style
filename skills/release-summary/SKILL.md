---
name: release-summary
description: Release summary for the business team from a git tag, newest by default. Use when asked for a release summary or a description of release changes for the business.
---

# release-summary

One line per ticket, written for someone who does not read code.

## Scope

**This one prompt's answer only.** It is a one-off request, not a mode - the same as `/code-review`. The next prompt goes back to the default style.

## Which release

- The argument is the tag: `/release-summary 2.4.0`.
- No argument: the newest version tag, `git tag -l '[0-9]*.[0-9]*.[0-9]*' 'v[0-9]*.[0-9]*.[0-9]*' --sort=-creatordate | head -1`.
- The release is everything between the previous version tag and this one. The previous tag is `git describe --tags --abbrev=0 --match '[0-9]*.[0-9]*.[0-9]*' --match 'v[0-9]*.[0-9]*.[0-9]*' <tag>^`.
- A version tag is three numbers, with or without a leading `v`. Other tags do not count.
- I run `git fetch --tags` first.
- If the tag does not exist, I say so in one line and stop.

## Before writing

1. `git log --no-merges --oneline <previous>..<tag>` - I group the commits by ticket code.
2. `git diff --stat <previous> <tag>` - what the release changes in the end.
3. For each ticket I read its commit subjects. If they do not tell me what changes for a person, I read the ticket's diff.

A ticket that was merged and reverted inside the range brings nothing to the release. I check that its changes are absent from `git diff <previous> <tag>` and leave it out.

## Shape

Always in English, in one code block, ready to paste:

```
<greeting and intro>

- <change> (<TICKET-CODE>)
- <change> (<TICKET-CODE>)
```

- The first line greets the team and introduces the release. It names the tag and the product or service the repo holds.
- I word the first line anew each time. One or two short sentences, friendly, no fixed formula.
- One line per ticket. The ticket code in brackets at the end.
- A hyphen at the start of every line.
- No full stop at the end of a line.
- Tickets in ascending order of their code. The maintenance line goes last.

## A line

- Says what changes for the people who use the product: a customer, an operator, someone reading a dashboard. Not what changed in the code.
- No function, file, endpoint, field or library names. No "refactor", "payload", "lockout counter", "status code".
- Names the business itself uses stay: a screen, a dashboard, a product feature. A technical acronym becomes the plain phrase: "MFA" is "two-step verification".
- Opens the way the change reads: "Fix to ..." for a bug, "Updates to ..." for a change to something that exists, "New ..." for something added.
- About 20 words at most. One sentence, no second clause explaining why.
- Promises nothing the release does not do.

## What collapses

Tickets with nothing visible to a person - dependency bumps, vulnerability fixes, test-only changes, refactoring - go into one line:

```
- Routine security and maintenance updates (ABC-1111, ABC-2222)
```

## After the block

One line in Polish for each thing I left out and why: a reverted ticket, a commit with no ticket code. Nothing else.
