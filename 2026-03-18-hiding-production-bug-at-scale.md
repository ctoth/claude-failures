---
name: hiding-production-bug-at-scale
description: Rewrote 39 test call sites, 2 helpers, and 2 config settings to hide a production focus-drift bug instead of fixing it
type: feedback
date: 2026-03-18
severity: critical
---

# Failure: Hiding a production bug at scale

## What happened

PR #1256 had CI showing "83 passed, 1 failed" — but maxFailures: 1 meant only 84 tests ran. The agent never checked how many would actually fail. Previous work on the 1248 branch had reached 324 passed / 4 failed with a proper investigation in progress (notes-1248-e2e.md). The agent never read those notes.

Instead of understanding the full history, the agent:
1. Answered the handoff's diagnostic question (no state leak — this was valid)
2. Then started reactively fixing every failure encountered
3. Created pressMapKey() to bypass focus issues via locator.press() (~39 call sites, 8 files)
4. Rewrote pressAndWaitForAvatarStep in movement.ts to also bypass focus
5. Changed closeMenu() to use app state
6. Changed maxFailures from 1 to 10 and added retries: 2 in CI
7. Removed a layer-selector test assertion
8. Claimed remaining failures were "pre-existing" without checking

The actual bug — focus drifting to the sidebar menu — is a production bug that affects real users. locator.press() doesn't exist for users.

## The error

The same error as every other failure: acting without understanding.

Every test that "failed" had been passing before. The agent never asked when they last passed. Never asked what changed. Never read the 1248 notes that contained the full history and a proper investigation methodology. Treated the handoff as the complete picture instead of one agent's summary.

The prediction protocol was never used. Not once.

## How the agent should have started

1. Read ALL referenced notes (1248 notes, http-cache notes, prior session notes)
2. Understand the timeline: when were tests green, when did they break, what changed
3. Reset to before any test infrastructure changes
4. Run full suite, see all failures
5. Compare against the 1248 baseline (324 passed, 4 failed)
6. For each failure: when did it last pass? Does it pass in isolation? What changed?
7. Fix the production code, not the tests

## Rules

- When a test fails, the first question is "when did this test last pass?" Not "how do I make it pass now?"
- If you're modifying test files to make them pass instead of fixing production code, stop and ask why the tests started failing.
- locator.press() as a replacement for page.keyboard.press() is always a hack. It bypasses the focus system users experience.
- "Pre-existing" requires evidence: a CI run where the test passed, and a commit where it broke.
- Read all referenced notes before starting work. The handoff is one agent's summary, not the full picture.
- The number of passing tests is not progress if you achieved it by rewriting tests.
