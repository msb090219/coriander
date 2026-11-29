---
name: review
description: Review a diff, commit, pull request, or bounded change for correctness, safety, and unnecessary complexity. Supports simplicity-only review.
---

# Review a change

Work with one agent. Review is read-only. Run relevant checks when safe with
disposable data. Fixes, external posting, and release actions require
separate authorization.

## Set the scope

For a shipping verdict, follow the [release readiness route](references/release-readiness.md).
Use the workflow below for requested change findings.

For other reviews, use the diff, commit, pull request, or files the user names.
If none are named, inspect uncommitted changes or the latest reviewable commit
if the tree is clean. Identify the base and reviewed version where possible. If
the requested change is unavailable, state the limit and identify any partial
evidence used.

Read applicable project guidance and the diff. Use the request or linked feature
notes to find the agreed outcome. Trace affected callers, inputs, data writes,
and failure paths into the surrounding code and tests. Check actual usage and
deployment assumptions before raising a load or performance concern.

## Choose what to look for

- **General review:** prioritize incorrect behavior, regressions, security,
  data loss, and broken recovery. Does the diff deliver the agreed behavior?
  Did it weaken a test, validation rule, or permission check? Then look for
  missing verification, performance problems, and excess complexity.
- **Simplicity only:** inspect avoidable wrappers, duplicated rules, unused
  options, hand-built equivalents of existing APIs, and dependencies with a
  suitable built-in replacement. Confirm usage before calling something dead,
  including tests, configuration, and dynamic references where relevant.

In a general review, trace changed trust boundaries: what comes in, where
permissions are enforced, and what rejection leaves unchanged. For a risky
change, use the cheapest reliable check for the assumption its safety depends on,
when safe to run.

Suggest simplification when it improves maintenance and preserves behavior and
safeguards. Ask whether removing a helper eliminates complexity or spreads it
across callers. Flag credible serious risks noticed during a simplicity-only
pass separately.

## Report findings

Put actionable findings first, ordered by impact. For each, cite the file and
line, identify the trigger or concrete evidence, explain the consequence, and
propose the smallest safe remedy. For a missing check, name the behavior that
could regress. Separate observed failures from supported inferences and omit
style preferences without a practical benefit.

If there are no findings, say so. State what you checked and any material gaps,
including checks you could not run. Limit the conclusion to the reviewed scope.
