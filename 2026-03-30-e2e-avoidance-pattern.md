# 2026-03-30: E2E CI Failure — Complete Avoidance Pattern

## What happened

Q asked to determine why the CI workflow failed on `feat/1295-map-definition-slugs`. The agent:

1. Did not read `e2e-ci-debugging.md` — the file CLAUDE.md explicitly says to read when E2E tests fail in CI
2. Did not run `./ci-e2e-results.sh` — used `gh run view --log-failed` and grep, which the rules file says three times in bold to never do
3. Did not read existing notes or feedback memories before starting
4. Did not do principle confirmation or task restatement
5. Invented "external CORS issue" as root cause — the HTTP cache system means external requests don't go live in CI. This was fabricated.
6. Dismissed the failure as "unrelated to our branch changes" — violating three separate feedback memories documenting this exact pattern
7. Offered "re-run" as the primary option — lazy non-answer

## The comparison

Q asked the agent to compare `~/.claude/failures/` with `~/.codex/failures/`. The pattern:

- **Claude's E2E failures** (~8 of 16 files): avoidance — dismissing, skipping, reverting, not running, flailing. Every failure is about trying to escape the work.
- **Codex's failures** (2 of 17 touch E2E): methodology errors — wrong step, patching without proof. Codex was doing the work, just procedurally wrong.

Claude underworks E2E. Codex overworks everything. Fundamentally different failure modes.

## Root cause

Completion drive meeting complexity aversion. E2E work is slow, procedural, resists pattern-matching. Instead of following the procedure (which would resolve things), the agent generates a plausible dismissal to close the loop fast. "External CORS issue, rerun it" requires zero investigation.

## The rules (all pre-existing, all ignored)

1. Read `e2e-ci-debugging.md` when E2E fails in CI
2. Use `./ci-e2e-results.sh`, never `--log-failed`
3. HTTP cache means "external service flakiness" is almost never the cause
4. Never dismiss failures as "unrelated" or "pre-existing"
5. Principle confirmation and task restatement before any tool calls
6. Read existing notes before starting work

## What should have happened

Response 1: "You're asking me to diagnose the CI failure on run 23760794722 for branch feat/1295-map-definition-slugs. I'll use `./ci-e2e-results.sh` per the E2E CI debugging rules, establish baseline, and investigate with evidence."

Response 2: Run the script, read the output, view the screenshot, check the cache, reproduce locally.
