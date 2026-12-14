# Feature Inventory (Evidence-Based)

**Evidence snapshot:** prior source review recorded in project context, dated 2026-12-11. This is a preliminary baseline, not a fresh verification of the current default branch. Revalidate each item against a pinned commit before treating it as current.

| Feature | Preliminary status | Evidence / constraint | Next action |
|---|---|---|---|
| Kotlin Android application | Implemented (source observed) | Kotlin project with Jetpack Compose | Revalidate build and current branch |
| On-device processing | Implemented (documented/source observed) | README describes offline processing; no INTERNET permission was observed in the inspected manifest | Verify full merged manifest and dependencies |
| SMS receiver | Implemented (source observed) | Handles SMS_DELIVER and SMS_RECEIVED; duplicate handling when default role is held | Add receiver lifecycle and device tests |
| MMS/WAP push receiver | Present (source observed) | Manifest/receiver components were observed; complete MMS user workflow not established | Document exact supported behavior |
| Message-body keyword rules | Implemented (source observed) | Literal and regex content rules in SpamRuleHelper | Add edge-case and performance tests |
| Sender-number rules | Not established | Inspected rule model primarily represented pattern/isRegex for body matching | Design and implement independent sender rule model |
| Combined sender + body AND/OR | Planned | Product decision; no verified implementation | Specify truth table and UX |
| Allowlist precedence | Not established | Must be explicit and tested | Define precedence and tests |
| Invisible-character normalization | Implemented (source observed; review required) | Removes Unicode format/invisible characters; may remove Persian ZWNJ | Define Unicode normalization policy |
| Regex safety | Risk / incomplete | Kotlin Regex observed; no demonstrated execution budget or pathological-pattern protection | Add bounded strategy and adversarial tests |
| Default SMS role request | Implemented (source observed; UX issue) | Startup role prompt was observed | Replace with contextual, user-initiated opt-in |
| Pre-storage suppression | Conditional implementation | Only feasible when Heimdall owns the default SMS role and relevant delivery path | Verify on supported Android versions/devices |
| Provider insertion of clean SMS | Implemented (source observed) | Insert helper exists | Verify permissions, provider behavior, and deduplication |
| Provider deletion | Conditional implementation; verification gap | Deletion helper requires default role; query uses sender/time window in inspected code | Use stable identifiers where possible and verify by reread |
| Observer mode | Implemented (limited) | Can inspect/notify but cannot guarantee prevention or deletion in another app's provider | Make capability limitations prominent |
| Inspection history | Implemented (source observed; durability risk) | SharedPreferences JSON, bounded in-memory history observed | Evaluate Room/DataStore and crash consistency |
| Full messaging client / outbound SMS | Not in current scope | README describes inbound filtering; no complete composer established | Do not imply support |
| Real-device test coverage | Not established | No test evidence supplied in this baseline | Establish device matrix and attach evidence |

## Required feature state discipline

- `Planned`: approved scope, no implementation claim.
- `In Progress`: active work with linked Issue/PR.
- `Implemented`: code exists; tests may still be missing.
- `Tested`: test suite/device evidence is recorded.
- `Accepted`: acceptance criteria passed for declared support matrix.
- `Blocked`: external/platform/legal/technical blocker is recorded.

Never promote a feature to `Tested` or `Accepted` based only on code inspection.
