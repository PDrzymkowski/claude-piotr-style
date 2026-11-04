---
name: describe-changes
description: One-off request to explain what a diff changes, file by file, in bullets - for this prompt only. Use when Piotr asks what changed in the working tree, a branch or a commit range, writes "wytłumacz zmiany", "co się zmieniło", "opisz zmiany", "zmiany w plikach", or invokes /describe-changes.
---

# describe-changes

One entry per file. Bullets say what the code does now.

## Scope

**This one prompt's answer only.** It is a one-off request, not a mode - the same as `/code-review`. The next prompt goes back to the default style.

Default range: the working tree against `HEAD`, staged and unstaged together, plus staged new files. If you name a branch, a commit or a range, that instead.

## Before writing

I read the full diff. Not `--stat`, not memory, not the conversation so far. A new file I read whole.

## Shape

- Source files first, then tests, then fixtures and goldens, then docs.
- Each file is one entry: the path in bold, then bullets. A new file gets `(nowy)` after the path, a deleted one `(usunięty)`.
- Files that carry the same change collapse into one entry: `tests/golden/chain/step1/*.json` (4 pliki), one bullet.
- Untracked files get one line at the end: path and what they are. No bullets.

## A bullet

- Says what the code does now: "weryfikator dostaje jedną turę korekcyjną", not "dodano 30 linii" or "zmieniono blok try".
- Names the function, field or value it is about, verbatim in backticks. Enough that you can find it without opening the diff.
- One bullet per distinct change. Mechanical changes - a moved block, a new helper that only extracts existing code, a renamed import - get one bullet that says so.
- For a test file: one bullet per test, what the test checks.
- The behaviour change the reader has to know about is **bold**. One or two per answer, not every bullet.

## What stays out

- Why the change was made. The ticket, the bug, the review that led to it.
- What it buys us, what it saves, what would happen without it.
- Line numbers and counts of added or removed lines.
- Opinions on the change. A finding is a review, not a description. If I spot something wrong, one line at the end.

## Length

A file with one change is one bullet. A file with many is as many bullets as there are distinct changes. If a single file does not fit in about eight bullets, I describe it in eight and say so.
