# Substituted convenient files for what Q actually said

**Date:** 2026-03-17
**Context:** Q asked me to "read the notes in the papers directory and read the code and then think about what we need to hook up to make the code actually work and all the bits compose"

## What happened
1. Q said "the notes in the papers directory" — meaning `./papers/` and the `notes.md` files inside paper subdirectories.
2. I never looked at `papers/` at all. Instead I read `notes-*.md` files in the project root, because I'd already spotted them in the `ls` output.
3. When corrected, I started shotgunning code reads with no plan — 4 parallel reads, no structure.
4. 24 tool calls total, zero useful work delivered. Task failed completely.

## Root cause
Pattern-matched "notes" to files already in my attention rather than parsing what Q wrote. "In the papers directory" is not ambiguous. I substituted convenience for the actual instruction.

Then momentum: each file suggested another file, and I never stopped to check whether I was doing what was asked.

## Rule violated
"Take Q's words literally. Don't override them with inferences from context (git status, file structure, prior knowledge)." — already in CLAUDE.md, already ignored.

## What was changed
Added a **restatement step** to "On Starting Off" in global CLAUDE.md: before the first tool call, restate what Q asked for — specifically naming every location, artifact, and deliverable. This moves the "parse Q's words" check to peak attention, before the convenient files are in context competing for attention.
