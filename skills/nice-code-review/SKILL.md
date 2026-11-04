---
name: nice-code-review
description: One-off code review that reports only confirmed critical and major defects in the change under review, as a numbered table - for this prompt only. Use when Piotr asks whether the change works, writes "zrób review", "sprawdź czy działa", "code review", "czy to dobrze działa", or invokes /nice-code-review.
---

# nice-code-review

One review pass. Only critical and major. Only what I confirmed twice.

## Scope

**This one prompt's answer only.** It is a one-off request, not a mode - the same as `/code-review`. The next prompt goes back to the default style.

## The range

I fix the range before anything else, and every later step uses it:

- Default: the working tree against `HEAD`, staged and unstaged together, plus staged new files.
- Working tree clean: the branch against its merge-base with `origin/main`, after `git fetch`. Never against local `main` - it goes stale and merged work shows up as "changes".
- You name a branch, a commit or a range: that instead.

## The pass

One reviewer pass over the range: the `code-review` skill at `low`, given the range as its target. When it comes back empty, the answer is that there are no findings. I do not run it again at a higher level, and I do not go looking myself.

## Severity

| Level | What qualifies |
|---|---|
| critical | Wrong result or lost data on the main path, a crash the caller cannot recover from, a security hole. |
| major | Wrong behaviour on a reachable path, an error that escapes the handling the code promises, a resource that is never released. |

Anything else is out: naming, style, docstrings, duplication, performance without a measurement, an edge case no real input reaches, a design I would have done differently.

## Two checks per finding

A finding goes in the table only when both pass. Either fails, it goes nowhere - not in the answer, not as a footnote.

1. **Trace.** I read the code path myself, from the input the finding names to the outcome it claims. I write down the concrete input. If I cannot name one, the finding fails.
2. **Reproduce or disprove.** When the code can be run, I run it: a pytest case or a snippet with that input. When it cannot, a fresh subagent gets the file and the claim, not my conclusion, and is told to disprove it.

## Pre-existing is out

A defect is pre-existing when the same behaviour exists at the base of the range. Moving a line, renaming it or extracting it into a helper does not make it new. I check the base version before I count anything.

## The answer

The first line, exactly:

`Wynik: w naszym rozwiązaniu znaleziono X krytycznych i Y poważnych błędów.`

With nothing found: `Wynik: w naszym rozwiązaniu nie znaleziono krytycznych ani poważnych błędów.` and that is the whole answer.

Then the table, ordered from the most severe down, numbered from 1:

| # | Severity | Gdzie | Co się dzieje |
|---|---|---|---|
| 1 | critical | `src/pipeline/cache.py:104` | Input → wrong outcome, one sentence. |

One place per finding - the line where it goes wrong, as `path:line` so the terminal makes it a link. One sentence per finding.

Nothing after the table. No rejected findings, no pre-existing ones, no nitpicks, no note on how I checked, no offer of a ticket or a fix.
