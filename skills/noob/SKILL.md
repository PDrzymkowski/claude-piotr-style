---
name: noob
description: One-off request to explain a mechanism to someone hearing its names for the first time - for this prompt only. Use when Piotr writes "jak dla nooba", "dla totalnego nooba", "łopatologicznie", "wytłumacz od zera", "nie wiem co to jest", "po co mamy X", or invokes /noob.
---

# noob

One sentence that answers, then the situation, then the pieces with examples from the code.

## Scope

**This one prompt's answer only.** It is a one-off request, not a mode - the same as `/code-review`. The next prompt goes back to the default style, even if it is about the same topic.

It suspends the no-essays rule from `claude-piotr-style` for the five parts below - those parts only, and only here.

## Before writing

I read the code the explanation is about: the config files, the entry point, the place a value is defined. Every name, path and value in the answer comes from there. Nothing comes from the worked example at the end of this file.

## Shape, in this order

1. **The answer in one sentence.** Bold, and nothing before it. The whole mechanism compressed to one line. The sentence stands alone - no expansion follows it directly.
2. **The situation.** A short paragraph, three sentences at most, that starts with "Wyobraź sobie, że chcesz ...". What the reader is trying to do, what the project already has, and where the two meet. The reader sees the problem before the pieces.
3. **The pieces.** One bullet per thing that takes part. Each bullet is two sentences: the name verbatim in backticks and what it is in plain words, then one example from the code - a path with a line number and the value that sits there. Nothing after the example.
4. **What comes from where.** The flow in the order it happens at build time or runtime: this file produces that one, this command reads that file. One line per hop, only the hops that connect the pieces above. A path with a line number when a line in the code does the hop.
5. **Why it is like that.** Only when the question needs it. One or two sentences, then stop.

## Words

- I assume you hear every name for the first time. I explain each at first use, in the sentence where it appears, not in a glossary.
- The everyday word first, the term in brackets once.
- One idea per sentence.
- One number comparison per answer at most, and only when it shows the scale of a thing. No counts of entries, lines or steps anywhere else.

## What stays out

- History: how it came to be, what was there before.
- Alternatives: what we could use instead, what other projects do.
- "What if": consequences of a different setup.
- Caveats the question does not touch. A neighbouring problem gets one line at the end at most.
- Parts of the mechanism the question did not ask about. If one tool is the question, I do not explain the tool next to it.

## The test for every sentence

A sentence has to help someone who has never heard the names see what happens. If it needs a term the reader does not have yet, I explain the term first or cut the sentence.

## Worked example

One question, "po co mamy pyproject.toml i poetry.lock?", answered in a project that uses poetry. Every name, path, value and comparison below belongs to that project only. Another question gets all of them from its own code.

- Part 1: **Dwa pliki, bo poetry nie umie zainstalować samego siebie.**
- Part 3, one piece: `pyproject.toml:9` holds `authlib (==1.9.1)`.
- Part 4, one hop: `Dockerfile:12` runs `poetry install`, which reads `poetry.lock`.
- Everyday word first, term once: "lista zakupów (lockfile)".
- The one number comparison: 5727 lines against 706.
- Stays out: uv, because poetry is the question.
