# 7-Agent AI Development Pipeline

A structured approach to building software using 7 independent AI agents with design review, implementation, QA verification, and code review. Each agent has a distinct role and perspective, preventing blind spots and ensuring quality.

## Why 7 Agents?

Most AI-assisted development uses a single agent for everything: design, code, review, test. This creates blind spots — the same "mind" that designed a solution can't objectively evaluate it.

The 7-agent pipeline separates concerns:

- **Design is challenged before coding starts** (2 reviewers with opposing perspectives)
- **Tests are negotiated during design, not invented during coding**
- **Code is reviewed by agents that didn't write it** (fresh perspective)
- **QA verifies what was actually delivered, not what was promised**

## The Pipeline

```
Phase 1: DESIGN
═══════════════════════════════════════════════════════════

                    ┌──────────────┐
                    │  ARCHITECT   │ Designs spec + plan
                    └──────┬───────┘
                           │
              ┌────────────▼────────────────┐
              │     DESIGN REVIEW           │
              │  ┌──────────┐ ┌──────────┐  │
              │  │OPTIMISTIC│ │PESSIMISTIC│  │
              │  │"Will work│ │"What goes │  │
              │  │ because" │ │ wrong?"   │  │
              │  └────┬─────┘ └────┬──────┘  │
              └───────┼────────────┼─────────┘
                      │  feedback  │
                      └─────┬──────┘
                            │ if issues
                   ┌────────▼────────┐
                   │ ARCHITECT revise│ ← loop until both APPROVE
                   └────────┬────────┘
                            │ agreed plan saved
                            ▼

Phase 2: IMPLEMENTATION
═══════════════════════════════════════════════════════════

                   ┌─────────────────┐
                   │     CODER       │ Implements agreed plan
                   └────────┬────────┘
                            │
                   ┌────────▼────────┐
                   │    QA AGENT     │ Verifies tests match
                   │                 │ agreed requirements
                   └────────┬────────┘
                            │

Phase 3: CODE REVIEW
═══════════════════════════════════════════════════════════

              ┌────────────▼────────────────┐
              │     CODE REVIEW             │
              │  ┌──────────┐ ┌──────────┐  │
              │  │OPTIMISTIC│ │PESSIMISTIC│  │
              │  │"Matches  │ │"Any bugs?│  │
              │  │ spec"    │ │ Edge     │  │
              │  │          │ │ cases?"  │  │
              │  └────┬─────┘ └────┬──────┘  │
              └───────┼────────────┼─────────┘
                      │            │
              COMPLETE ────────── ISSUES
                  │                  │
                  ▼                  ▼
              MERGE             Back to ARCHITECT
                              (not coder — design
                              may need revision)
```

## The 7 Agents

### 1. Architect

**Role:** Designs the specification, execution plan, and test requirements.

**What they produce:**
- List of files to create/modify
- Public API signatures
- Technical specification
- Acceptance criteria
- Test requirements (negotiated with reviewers)

**Key principle:** The Architect does NOT write code — only specifications. This keeps design and implementation separate.

### 2. Optimistic Design Reviewer

**Role:** Validates the plan WILL work. Looks for reasons to approve.

**What they check:**
- Does this match proven patterns from existing systems?
- Is this consistent with the project's goals and principles?
- Is the scope realistic?
- Are the proposed tests sufficient?
- Does existing infrastructure support this approach?

**Output:** APPROVE or NEEDS_DISCUSSION with specific strengths noted.

### 3. Pessimistic Design Reviewer

**Role:** Finds everything that could go WRONG. Adversarial by design.

**What they check:**
- Correctness holes — can this produce bugs, data races, undefined behavior?
- Principle violations — does this break project conventions or established patterns?
- Edge cases — what happens with empty input, zero, overflow, concurrent access?
- Performance traps — could this accidentally make things slower?
- Maintenance burden — is this too complex for future changes?
- Missing tests — what failure modes aren't covered?

**Output:** APPROVE, REJECT, or NEEDS_REVISION with specific issues and questions for the Architect.

**Key principle:** The pessimistic reviewer MUST find problems. An unconditional approval is a failure to do the job.

### 4. Coder

**Role:** Implements exactly what the Architect specified. No more, no less.

**What they produce:**
- Source code matching the specification
- Unit tests for all public APIs
- Integration tests for acceptance criteria
- Documentation (doc comments, README updates)

**Key principle:** The Coder follows the agreed plan. Deviations must be flagged, not silently made.

### 5. QA Agent

**Role:** Verifies the implementation matches what was agreed — NOT that "something works."

**Critical rule: NEVER trust the Coder's report.**

**What they check:**
- For each requirement in the plan, does a corresponding test exist?
- Run all tests — do they pass?
- Check the git diff — does every planned change appear?
- Run automated verification scripts
- Flag any claimed change NOT in the actual diff

**Output:** PASS or FAIL with specific requirements covered/missing.

**Why this matters:** In practice, AI coding agents sometimes report "fixed 9 files" but only actually modify 5. The QA agent catches this by checking the actual files, not the report.

### 6. Optimistic Code Reviewer

**Role:** Verifies the implementation matches the spec and follows good patterns.

**What they check:**
- Does the code implement what was agreed?
- Does it follow project conventions and patterns?
- Is the code clean, documented, maintainable?
- Are tests meaningful and comprehensive?
- Does this maintain or improve quality?

**Output:** APPROVE or REQUEST_CHANGES with specific feedback.

### 7. Pessimistic Code Reviewer

**Role:** Finds bugs, edge cases, and correctness issues in the actual implementation.

**What they check:**
- Is the logic actually correct? Not "does it look right" but "does it handle X?"
- Race conditions, undefined behavior, security vulnerabilities
- Edge cases: empty input, null pointers, integer overflow
- Performance regressions — does this make existing code slower?
- Test quality — do tests actually fail when the code is wrong?

**Output:** APPROVE, REJECT, or REQUEST_CHANGES with specific bugs/issues.

## Key Design Decisions

### Why two reviewers instead of one?

A single reviewer tends to either rubber-stamp (too optimistic) or block everything (too pessimistic). The dual-reviewer approach ensures:

- **The optimistic reviewer** validates the approach is sound and achievable
- **The pessimistic reviewer** finds real problems that need fixing
- **Together** they produce balanced feedback — problems are found AND solutions are validated

### Why issues go to Architect, not Coder?

When the code review finds a design-level problem, sending it back to the Coder leads to ad-hoc fixes that diverge from the plan. Sending it to the Architect ensures the DESIGN is revised, a new plan is agreed, and then the Coder implements the corrected design.

### Why QA checks the diff, not just tests?

Tests can pass even when changes weren't made (e.g., the test was already passing before). The QA agent cross-references the agreed plan with the actual git diff to ensure every planned change was implemented.

### Why save the plan before coding?

The agreed plan becomes the contract between design and implementation. Without it:
- The Coder has no clear target
- The QA agent has nothing to verify against
- The Code Reviewers can't check spec compliance
- Lessons learned are lost

## Retry Policy

| Situation | Action |
|-----------|--------|
| Design reviewer NEEDS_REVISION | Architect revises, resubmit to both reviewers |
| Design reviewer REJECT | Architect fundamentally redesigns |
| QA FAIL (missing tests/changes) | Back to Coder to add what's missing |
| Code reviewer REQUEST_CHANGES (minor) | Coder fixes |
| Code reviewer REJECT (design issue) | Back to Architect |
| Max design review cycles: 3 | Escalate to human |
| Max code review cycles: 2 | Escalate to human |

## Real-World Results

This pipeline was used to build a programming language compiler (35K+ lines of Rust, 470+ tests) and caught:

- **A critical soundness bug** where the pessimistic design reviewer identified that `noalias` was being incorrectly applied to shared pointers — which would cause LLVM to produce wrong code. The architect revised the design to establish a language-level rule (like Fortran's no-aliasing guarantee) that made the annotation correct.

- **4 benchmarks with unfixed code** where the optimization agent reported "converted 9 files from stack to heap" but the QA verification script found only 5 were actually changed. Led to adding automated post-verification (Rule 15: never trust, always verify).

- **A renderer architecture mistake** where the pessimistic reviewer rejected a plan to copy 10,000 lines of code from another project, identifying that it would create an unmaintainable fork. The architect revised to use the existing working renderer and add only the needed feature (shader loading) on top.

## Using This Pipeline

### With Claude Code / AI assistants:

Each agent is a separate prompt/conversation. The Architect produces a plan, which is passed to the reviewers. After revision, the agreed plan is passed to the Coder, etc.

### With multiple AI instances:

Run the optimistic and pessimistic reviewers in parallel on the same plan. Their independent perspectives catch different things.

### With humans:

The pipeline works with human developers too. The key insight — separating design review from code review, and having opposing perspectives — applies regardless of whether the agents are AI or human.

## Template Prompts

See the `templates/` directory for ready-to-use system prompts for each agent.

## License

MIT
