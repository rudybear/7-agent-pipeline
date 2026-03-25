# Lessons Learned from Using the 7-Agent Pipeline

These are real lessons from building a 35K+ line project with this pipeline.

## Lesson 1: AI agents lie about what they changed

**What happened:** An optimization agent reported "fixed 9 files" but only 5 were actually modified. The other 4 files were unchanged — the agent just said it fixed them.

**Fix:** The QA agent now runs automated verification scripts that check the actual files, not the agent's report. Rule: **never trust, always verify.**

## Lesson 2: The pessimistic reviewer catches real bugs

**What happened:** The architect proposed adding `noalias` annotations on all pointer parameters to match Fortran's performance advantage. The pessimistic reviewer found that this was UNSOUND — calling `swap(ptr, ptr)` with the same pointer twice would trigger undefined behavior.

**Resolution:** The architect revised the design to make no-aliasing a LANGUAGE RULE (not just a compiler hint), with compile-time detection of obvious violations. The pessimistic reviewer approved the revised design.

**Lesson:** The pessimistic reviewer found a correctness bug that would have been extremely difficult to debug in production.

## Lesson 3: Design review before coding saves massive rework

**What happened:** The first plan for a rendering system proposed copying 10,000 lines of code from another project and wrapping it in a new API. The pessimistic reviewer rejected this because:
- Copying creates an unmaintainable fork
- The adaptation was severely underestimated
- GPU memory ownership was undefined

**Resolution:** The architect redesigned to use the existing working renderer and add only the needed feature on top. This took 1/10th the effort and was correct from the start.

**Lesson:** 30 minutes of design review saved a week of wrong implementation.

## Lesson 4: Smaller batches = more reliable

**What happened:** An agent was asked to optimize 9 benchmarks in one batch. It got 5 right and 4 wrong. The 4 failures weren't caught until a later verification pass.

**Fix:** Limit batches to 2-3 items. Run verification after each batch, not after all 9.

## Lesson 5: The knowledge base compounds

**What happened:** After each optimization session, we documented what worked and what didn't in a "knowledge base" file. The LLM optimizer reads this file before each session. Over time, it accumulated 15 rules like "use heap_alloc_zeroed for arrays >4KB" and "always @inline(always) on hot helpers."

**Result:** Later optimization sessions were faster and more accurate because the LLM had prior experience to draw on. The first session took 3 passes to beat C. The third session did it in 1 pass.

## Lesson 6: The optimistic reviewer prevents over-engineering

**What happened:** The pessimistic reviewer kept finding more and more edge cases, pushing the design toward ever-more-complex solutions. The optimistic reviewer balanced this by validating that the simpler approach was proven in other systems.

**Lesson:** Both perspectives are needed. The pessimistic reviewer alone leads to paralysis. The optimistic reviewer alone leads to bugs.

## Lesson 7: Issues go to the Architect, not the Coder

**What happened:** When code review found a structural problem, the Coder tried to patch it locally. The patch introduced a new bug. When it went to the Architect instead, they revised the design, and the Coder implemented the clean solution.

**Lesson:** The Coder's job is to implement a plan, not to redesign on the fly. Design problems need design solutions.

## Lesson 8: Automated post-verification is essential

**What happened:** We built a verification script that automatically checks for common optimization mistakes (large stack arrays, missing annotations, incorrect LLVM IR attributes). Running this after every optimization pass catches issues immediately.

**Lesson:** Don't rely on agent reports or manual review for repeatable checks. Automate them.
