---
name: release
description: Check whether a feature or final release candidate is ready to ship. Verify applicable quality, security, runtime, and recovery criteria for the requested scope.
---

# Assess release readiness

Work sequentially with one agent. Assess without changing the candidate. Use
safe environments and disposable data. Get separate authorization to fix code,
publish, merge, deploy, or access production systems, data, or credentials.

## Identify what is shipping

Record the intended revision, uncommitted changes that affect it, and any
artifact's path and checksum when available. Use the release criteria in the
request, project guidance, and linked release procedures. Identify affected
users, systems, and trust boundaries. Surface missing criteria or an ambiguous
candidate.

## Choose the scope

- **Feature readiness.** Check the named feature against its acceptance criteria,
  including any linked feature note. Exercise affected paths and relevant failure
  cases. Flag related release prerequisites. Limit the verdict to the feature.
- **Final release.** Identify what's shipping against the previous release or
  agreed baseline when available. Check the whole candidate's required gates
  and whether included changes work together. Reuse current feature evidence
  and verify gaps that matter to shipping. A separate feature pass is optional.

## Verify the applicable gates

- **Quality.** Run the required build, lint, type, and test checks. Exercise the
  riskiest changed user path through the shipped artifact or intended entry
  point where possible.
- **Security and privacy.** Check affected input and permission boundaries,
  least-privilege access, and safe production defaults. Where applicable, verify
  test and production credentials are isolated and logs or artifacts omit
  sensitive data. Inspect relevant dependency and security scan results under
  the project's policy. Report locations and impact without exposing secrets.
- **Reliability.** Check meaningful failure and recovery paths. Where the change
  depends on network services, verify applicable timeout and retry limits.
- **Rollout and recovery.** Check affected configuration, health checks, and
  upgrade or migration behavior where relevant. Verify the required rollback or
  recovery path with safe data when possible.

Use existing project checks. Reuse results only when they cover this candidate
and their inputs are unchanged. Record what each command or procedure actually
verified. Keep source-level checks, packaged smoke tests, simulations, and
hardware or environment-specific evidence distinct.
Reuse relevant design or user walkthrough findings for the same candidate when
available. Base gate decisions on observed behavior and the release criteria.

## Give a scoped verdict

Lead with the verdict for the requested scope. For a final release, briefly
summarize what's shipping and the main risks. Summarize passing evidence and
list failed or unverified required checks with their next actions. Mark readiness
blocked if the candidate or criteria are unclear, a required check fails or
lacks current evidence, or a material release risk remains unresolved. Say ready
only within the verified scope. Leave the ship decision with the user.
