---
name: review-loop
description: "Automatically get independent review before completing changes or opening a PR, or when explicitly requested. Re-read after context compaction. Subagents must not start a review loop unless explicitly assigned."
---

# Review Loop

Use the latest available version of each named model family unless the user or this skill explicitly specifies a version. Pass this rule to delegates.

After implementation and relevant checks, have **GPT Astra at `xhigh` effort** independently review the change. Keep the current implementer and use one reviewer per round. Stop when no fixes need review and no worthwhile objections remain.

Give each round a fresh reviewer context with the task, constraints, key assumptions and non-goals, complete change (including uncommitted and new files), and validation results. Use judgment about sharing previous findings and responses: withholding them initially can reduce anchoring, while sharing them helps verify fixes and resolve objections. Ask the reviewer to assess the approach and implementation against the goals and constraints and identify real problems, design flaws, improvements, or unnecessary complexity. Reviewers inspect and test; they do not edit task files or start more review loops.

The implementer verifies each finding, fixes real issues within scope at their root cause, and validates the result. Rethink, simplify, or redesign the underlying approach—including removing unnecessary complexity—when findings expose a flawed design or keep piling up in the same area, rather than layering point patches or punting genuine bugs to end the loop. Do not yield merely because the reviewer makes a detailed case, labels something material, or has not approved it: treat simplicity, code size, and auditability as real costs, and push back with reasons on false positives, issues outside our scope or assumptions, or changes whose complexity or maintenance risk outweighs their value. For review-only requests, report findings without making fixes or repeatedly reviewing unchanged code.

Repeat when fixes need review or worthwhile objections remain. Keep the source stable during each review and track which version was reviewed; a HEAD SHA alone does not cover uncommitted changes. Keep the round count across continuations.

If the reviewer cannot run, leave the change unreviewed and report the gap rather than substituting another model. Follow the environment's delegation instructions and the task's existing authorization.

In the final response, briefly state the reviewer, effort, rounds, significant outcomes, and any rejected findings or review/validation gaps (including results not yet checked in real use). Claim reviewer approval only for the exact version actually approved.
