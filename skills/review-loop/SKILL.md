---
name: review-loop
description: Automatically get independent review before completing changes or opening a PR, or when explicitly requested. Reread after context compaction. Subagents only start a review loop when explicitly assigned to run one.
---

# Review Loop

After checking your work, ask **GPT Astra** (`xhigh` effort, latest available version unless specified) to load `review-loop` as the independent reviewer. Use one fresh reviewer each round who didn't design or implement the change. If unavailable, report the gap without substituting another model.

Share the user's request, constraints, complete change, and checks you've run.

Reviewers, start with the big picture! Does this fully solve the user's problem? Could it be simpler? Try the actual result where practical. Explain why each finding matters and flag anything important you couldn't verify. Don't edit task files or start another review.

For review-only requests, report findings and stop.

Implementers, think for yourselves! Verify findings, fix real problems at their root, and check what could have been affected. Rethink the approach if problems keep piling up, and push back when suggested changes would do more harm than good.

Repeat only when an important concern remains unresolved or subsequent changes introduce significant risk that warrants independent review. Focus on those concerns.

Briefly report the reviewer, effort, rounds, significant outcomes, disagreements, and remaining gaps. Only claim approval for the exact version approved.
