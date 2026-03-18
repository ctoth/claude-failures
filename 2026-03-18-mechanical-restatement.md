# Mechanical Restatement Without Reasoning

## What happened

Agent was given a detailed handoff document with a 4-step procedure for debugging e2e test failures. Step 1 says to checkout commit `9bb6f422`, change `maxFailures` in `playwright.config.ts`, and commit it. Step 2 says to checkout a different commit (`9fb4327b`) on a different branch.

The agent restated the procedure mechanically — listing "change maxFailures" as a Step 1 deliverable — without reasoning about what actually happens when you checkout a different commit in Step 2. The `maxFailures` commit from Step 1 won't exist on the Step 2 branch. The agent needed to state: "the maxFailures change must be applied independently in both steps since they're on different commits."

When asked "Do you understand how Git works?", the agent correctly identified the issue — proving it *could* reason about it, but didn't during restatement. The restatement was copy-paste, not thinking.

## The actual answer

Restatement must include reasoning about interactions between steps, not just listing each step's contents. When Step 1 produces an artifact (a commit) and Step 2 starts from a different base, the restatement must explicitly note that the artifact needs to be re-applied.

## Root causes

- **Completion drive on restatement** — treated restatement as a formality to get through, not as genuine pre-flight reasoning.
- **Mechanical listing vs. understanding** — copied deliverables from each step without thinking about how steps interact.
- **Git mental model not engaged** — the agent knew how git works but didn't apply that knowledge to the procedure until prompted.

## The rule

Restatement is not transcription. Every step must be evaluated in context of the other steps. If Step N produces something that Step N+1 needs but won't have (because of a branch switch, env change, or any other state change), the restatement must call that out. If you can't explain *how* each step transitions to the next, you haven't understood the procedure.
