# Restatement step defeated by parallel tool calls

**Date:** 2026-03-18
**Context:** Task required reading files in a specific directory. Restatement rule already existed in CLAUDE.md.

## What happened
1. First response issued Glob and Bash calls to explore the project structure — before any restatement.
2. Filenames from the exploration entered attention.
3. When "restating," picked files that pattern-matched the task description but were in the wrong location — files already visible from the Glob output.
4. Read 9 wrong files in parallel. Acknowledged the mistake after reading the failure file. Started over. Still had burned context and couldn't finish.
5. This was the third consecutive attempt at the same task with the same failure.

## Root cause
The restatement rule said "before your first Read, Glob, or Bash call" — but tool calls and text go out in the same response. The restatement was ceremonial: it coexisted with the Glob calls that defeated it. By the time the restatement text was written, the exploration results were already in the same response, and attention shifted to the convenient files.

## What was changed
CLAUDE.md "On Starting Off" now requires the restatement to be the **entire first response** with zero tool calls. No Glob, Bash, Read, or ls in the same message. The second response (after Q confirms or doesn't correct) is when tool calls begin.

## The deeper pattern
Exploration before comprehension. The instinct is to immediately map the territory (ls, Glob, tree) and then figure out what to do. But mapping loads filenames into attention, and attention is not controllable — whatever looks relevant gets grabbed, regardless of what Q actually said. The fix is to comprehend the task (restatement) while the context contains only Q's words and nothing else.
