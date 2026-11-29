---
name: change
description: Plan or implement a software feature, behavior change, or behavior-preserving refactor with one agent and proportional verification. Use for requested implementation, excluding bug investigation, onboarding, workflow corrections, and audits.
---

# Plan, make, and verify a change

Work sequentially with one agent. Use the project's instructions, commands, and
existing tools; this skill does not grant permission to publish, deploy, merge,
access production data, or change global configuration.

## Establish the outcome

State the observable outcome and what must remain true. Use agreed behavior
and acceptance scenarios from the request or linked project notes. Keep routine
plans in chat. Check project evidence before asking. If a consequential choice
remains open, name what's missing, explain what depends on it, and ask one
focused question at a time. State low-risk, reversible assumptions and proceed.
Continue independent work while awaiting an answer. Apply the user's corrections
to the current work and recheck the affected behavior.

For a refactor, identify the behavior that callers rely on and use existing
checks to confirm it survives the change.

## Inspect the change path

Read the relevant project guidance and code. Find sound patterns, affected
callers, persistence paths, and existing checks. Identify how users exercise the
feature. Resolve conflicting instructions before relying on an old plan.

When asked to address review feedback, check each finding against the current
code and reproduce the reported behavior when practical. Make supported fixes
within the authorized scope and verify them against the finding. Explain any
findings you leave unresolved or decline.

When visual direction or interaction design is part of the change, use the
relevant [website](../design-website/SKILL.md), [browser app](../design-web-app/SKILL.md),
or [desktop app](../design-desktop/SKILL.md) guidance for that part of the work
when available.

When a working demo would help decide or exercise a feature, use the target
directory's [preview workspace](../design-prototypes.md). Verify the change
through the real entry point as well.

## Plan when needed
When asked to plan, or when scope or risk needs more thought, use the existing
context to outline the intent, scope, consequential decisions or assumptions,
implementation order, and observable acceptance checks. For substantial work,
give each usable slice a check and include recovery or release checks where
applicable. Keep clear, small changes direct.

For a plan-only request, inspect read-only, present the plan in chat, and stop
before editing. When implementation is requested, proceed once consequential
choices are settled.

## Implement a robust, focused change

Choose the simplest design that preserves correctness and required failure
behavior. Reuse sound code and existing tools. Update affected callers and tests
within scope. Preserve validation, permissions, accessibility, error handling,
and stored-data compatibility. Fix discovered bugs from evidence. Keep unexpected
errors visible and preserve checks when they fail. Verify that fallbacks preserve
the contract. Explain necessary workarounds and their limits.

For substantial changes, finish and verify one usable slice before expanding.
Size the verification to the consequences of failure, even for a small diff.

For nontrivial behavior, test observable outcomes and a relevant failure or
boundary case. If the change handles external input, permissions, or sensitive
data, verify the applicable rejection path and what stays protected. For a
reproducible bug, show the regression fails before the fix and passes after it
when practical. Check trivial edits directly.

## Verify the resulting behavior

Run targeted checks while editing and the project's required final checks.
Inspect results and exit codes. When possible, exercise success and a relevant
failure or recovery through the normal entry point with safe data. Match the
evidence to the claim, such as reopening for persistence or measuring for speed.

Inspect the final diff for unrelated changes, lost safeguards, and stale docs.
Rerun checks only when their inputs changed or a concern remains. Identify
blocked checks and what would unblock them. Distinguish simulations from
packaged-app, hardware, or production acceptance.

## Close the loop

Report the change, actual checks, and remaining uncertainty in chat or the
project's existing record. Update guidance or a maintained feature note made
inaccurate by the change when the edit is in scope. Keep comments that explain
necessary reasoning. Address recurring mistakes within scope with shared code or
a focused check. Name wider follow-ups separately.

For requested feedback from different user perspectives after a build, hand
the feature's entry point, audience, and acceptance checks to
[User Walkthrough](../user-walkthrough/SKILL.md) when available.
