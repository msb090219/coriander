---
name: debug
description: Investigate and fix a reported software bug or failing check with one agent, using reproduction, causal evidence, and regression verification. Use for unexpected behavior, not planned features or broad repository audits.
---

# Investigate and fix a bug

Work sequentially within the requested scope and existing permissions. Use project
guidance and tools; no review agents or mandatory planning documents. For a bug,
use this procedure instead of loading a general feature workflow as well.

## Reproduce before changing behavior

Use agreed behavior from the request or linked feature notes to establish the
expected result. Identify the actual result and smallest trigger. Inspect the
error and environment. Reproduce with disposable data instead of altering a real
profile or production system. Run an existing relevant test first if available.

If a focused reproduction would help the user inspect the defect, use the
target directory's [preview workspace](../design-prototypes.md). Label any
simulation and verify the defect through the real entry point when possible.

If reproduction is unavailable or intermittent, state that limitation and collect
targeted evidence such as a stack trace, timing, or state transition. Do not claim
the cause is confirmed or the bug fixed from an unverified guess.

## Locate the cause

Trace the failing value or transition back through its producers and callers.
Inspect all callers of the shared function you intend to change, including tests
and configuration references. Compare a working path or recent relevant change
when useful. Distinguish observations from hypotheses.

State a hypothesis and the smallest check that could disprove it. Use focused
instrumentation without exposing secrets or user data. Revise the hypothesis
after a failed fix. If two fixes relying on the same assumption fail the same
check, test that assumption directly before patching again. Avoid speculative
patches, arbitrary delays, and swallowed errors. If evidence is unavailable,
name the blocker and what would resolve it.

## Fix and protect the behavior

Use an existing regression test if it already demonstrates the defect. Otherwise
add a small test derived from the expected behavior, confirming it fails for the
intended reason before fixing the code when practical. A broken import, setup
error, or assertion mirroring implementation is not a reproduced behavioral bug.

Prioritize a robust fix over speed, token savings, or diff size; choose the simplest
design that satisfies the required behavior and failure cases. Fix the first
incorrect decision in the shared path. Preserve validation, error
handling, stored-data compatibility, and affected callers. Prefer a focused change
over guards that hide an invalid state. Check a nearby boundary or failure case
where it could reveal an incomplete fix. Do not weaken tests to obtain a pass.
Do not make failures look successful or rationalize symptom patches in comments.
A legitimate fallback needs a verified contract; a necessary workaround needs
evidence and an explicit limitation. Report unresolved causes as unresolved.

## Verify and report

Rerun the original reproduction and relevant regression checks on the final code,
then the project's required checks. When tools permit, repeat the triggering
sequence through the normal entry point with disposable data and verify the
observable result, including recovery or persistence when relevant. Inspect
the diff and remove temporary diagnostic changes that are no longer needed.
Repeat checks only after relevant edits or for unresolved concerns.

Report the observed cause, fix, executed evidence, and pending checks. Distinguish
inferred behavior from runtime evidence, and source checks from packaged/hardware
acceptance. Keep routine results in chat or the existing project record. Suggest
broader safeguards only when the demonstrated failure justifies them; do not turn
each bug into another global instruction or new report file.
