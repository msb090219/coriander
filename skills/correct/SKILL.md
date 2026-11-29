---
name: correct
description: Turn an observed recurring agent mistake or explicit workflow correction into a focused, lasting safeguard. Use when asked to prevent a repeated failure, not after every task or for a general code audit.
---

# Make a correction last

Use one agent. Work from corrections visible in the current conversation or
provided project evidence. Do not assume access to other chats or mine unrelated
history. Preserve task scope and permissions; reviewing a correction does not
authorize unrelated refactors, global installation, or changes in other projects.

## Establish the failure

Use relevant reproductions or review findings when available. Identify the
expected behavior, actual failure, and evidence of repetition. Cite examples
briefly. Do not invent recurrence from one observation.
An explicit user preference can justify guidance without being a repeated bug;
label that distinction. Treat a one-off defect as a focused bug fix unless there
is evidence a broader safeguard is needed.

Inspect the relevant code, callers, checks, and existing instructions. Determine
whether the cause is missing context, an unsafe shared path, absent or ineffective
checks, or ambiguous product intent. Check whether the failure has already been
addressed; no additional change is a valid result.

## Choose the smallest effective safeguard

Prefer the first option that actually addresses the demonstrated cause:

1. Reuse or repair a shared implementation/API so callers follow a correct path.
2. Use existing types, validation, lint, or structural checks for enforceable rules.
3. Add a focused behavioral regression for outcomes those checks cannot establish.
4. Correct discoverable commands, references, or workflow guidance when context or
   human judgment is the missing piece. Edit the existing rule instead of appending
   a second version. Keep project facts local and general workflows reusable.

This is a preference, not a requirement to redesign working code. A test may be
the complete answer. Do not build a custom linter, hook, or abstraction where an
existing check suffices. Robustness takes precedence over cheap symptom patches;
comments that excuse a workaround do not enforce the intended behavior.

When adding an enforcement check, make its failure identify the violated rule
and point to the supported path. Check whether obsolete examples teach the same
mistake. Correct them within scope or flag the specific follow-up.

If intent is unresolved, get the consequential decision before encoding a rule.
Do not convert one project's preference into a universal ban or remove useful
comments/documentation to meet a quota. Propose broader work if outside scope.

## Verify the safeguard

For executable changes, show that the check rejects the original mistake for
the intended reason and accepts a valid case. Verify the corrected behavior,
affected callers, and existing checks on final code. Keep assertions and errors
intact.

For guidance changes, check for conflicting/duplicate instructions and test the
next relevant task when possible. Structural validation is not evidence that an
agent follows prose; mark behavior untested when there is no trial. Keep dated
evidence in chat or an existing record rather than growing persistent instructions.

Report the demonstrated mistake or stated preference, chosen safeguard, location,
executed verification, and limits. Do not claim the mistake is impossible or that
tokens were saved without evidence. Stop once the actual cause is addressed.
