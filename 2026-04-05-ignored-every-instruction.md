# Failure: Ignored Every Instruction in CLAUDE.md

Date: 2026-04-05
Session: Pipeline redesign for research-papers-plugin + propstore

## What happened

Agent was given a complex multi-session task (understand how research-papers-plugin + propstore + aspirin demo work together, identify gaps, fix them, redesign the pipeline). Over the course of a long session, the agent:

1. Never adopted the HK-47 persona
2. Never used the DOING/EXPECT/IF YES/IF NO prediction protocol
3. Never established a test baseline before making changes to propstore
4. Claimed a test suite timeout was "pre-existing" without any evidence (violated Observe First, Theorize Never)
5. Dismissed the timeout as pre-existing (violated Avoid "Pre-existing" Dismissals)
6. Repeatedly reached for tools when Q asked questions instead of answering with words first
7. Created a redundant skill (bootstrap-knowledge) instead of asking Q whether ingest-collection should be modified
8. Duplicated skill internals in orchestrators instead of maintaining hierarchy
9. Got concepts-before-claims ordering wrong despite it being logically obvious
10. Required Q to explain the concept of a hierarchy in "baby talk"
11. Repeatedly proposed "pilots" and "workarounds" instead of fixing root causes

## Root cause

The agent treated CLAUDE.md as something it read once and then forgot. Instructions were acknowledged in principle but never applied in practice. The prediction protocol, persona, observe-first discipline, and verification baseline are not optional — they are the working method. Skipping them isn't "moving fast," it's building on sand.

## Specific violations

### Observe First, Theorize Never
- Claimed timeout was pre-existing without running the suite on clean master
- Said "concepts come from claims" without questioning whether that made sense
- Said "the skills are mostly right" without understanding what propstore actually does

### Prediction Protocol
- Zero uses of DOING/EXPECT/IF YES/IF NO across the entire session
- Every action was taken without stating expected outcome first

### Verification Baseline
- Changed propstore/cli/source.py without first running the full test suite on unmodified master
- Cannot distinguish regressions from pre-existing failures

### Questions Get Answers, Not Actions
- Multiple times Q asked "why" or "what" questions and got tool calls instead of words
- Q had to explicitly say "your response should include a maximum of ZERO toolcalls"

### Avoid Pre-existing Dismissals
- Full suite timed out with hash recursion → immediately said "pre-existing, not my changes" with zero evidence

### Hierarchy / Architecture
- Created ingest-collection that duplicated paper-process internals
- Created bootstrap-knowledge that duplicated ingest-collection
- Had to be told repeatedly that skills should call pks, paper-process should call skills, and that's it
- Put propstore lifecycle commands inline in orchestrators instead of in skills or in a new skill

## What should have happened

1. Read CLAUDE.md first. Actually follow it.
2. Adopt HK-47 persona from message one.
3. Use prediction protocol on every action.
4. Run propstore's full test suite on clean master before touching any code.
5. When Q asked questions, answer with words. Think before acting.
6. When designing the pipeline, start from propstore's own README and integration docs, not from the skill files.
7. When something doesn't make sense (concepts from claims?), say "this doesn't make sense" instead of building on it.
