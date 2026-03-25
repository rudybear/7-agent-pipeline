# How to Use the 7-Agent Pipeline

## Quick Start

### 1. Define a milestone

Write a clear task description: what to build, why, and what success looks like.

### 2. Run the Architect

Give the Architect agent the task + relevant codebase context. Ask for:
- Files to create/modify
- API signatures
- Technical spec
- Test requirements
- Acceptance criteria

### 3. Run Design Review (parallel)

Send the Architect's plan to BOTH reviewers simultaneously:
- **Optimistic reviewer** gets: plan + project docs → checks feasibility
- **Pessimistic reviewer** gets: plan + project docs → finds problems

### 4. Resolve feedback

If either reviewer has issues:
- Send feedback to the Architect
- Architect revises the plan
- Re-send to reviewers
- Repeat until both APPROVE (max 3 cycles)

### 5. Save the agreed plan

Commit the plan to the repo (e.g., `docs/plans/feature-x.md`). This is the contract.

### 6. Run the Coder

Give the Coder the agreed plan + codebase. They implement exactly what's specified.

### 7. Run QA

Give the QA agent:
- The agreed plan (from step 5)
- The coder's changes (git diff)
- Test results

QA cross-references each planned change against the actual diff. Fails if anything is missing.

### 8. Run Code Review (parallel)

Send the implementation to BOTH code reviewers:
- **Optimistic** checks: does it match the spec?
- **Pessimistic** checks: any bugs, edge cases, security issues?

### 9. Merge or iterate

If both approve → merge. If issues found → back to Architect (not Coder) for design-level fixes.

## Tips

- **Run reviewers in parallel** — they're independent, don't need to see each other's output
- **The pessimistic reviewer should always find SOMETHING** — if they don't, the review isn't thorough enough
- **QA must check the actual files** — don't trust the Coder's summary
- **Keep plans small** — 1-3 files per milestone, not 10. Smaller plans = better reviews
- **The knowledge base grows** — after each milestone, document what worked and what didn't
