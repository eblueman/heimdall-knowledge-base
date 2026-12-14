# Architecture

## Current implementation observations (preliminary)

The previously inspected source tree was a Kotlin Android application using Jetpack Compose. The inspected build configuration reported compileSdk 34, minSdk 26, targetSdk 34, versionCode 8, versionName 1.0.7, and Java/Kotlin 17. These values are a historical snapshot and must be rechecked from the current repository.

Observed components included:
- `SmsReceiver.kt` — inbound SMS broadcast handling and filter invocation.
- `SmsRoleHelper.kt` — default SMS role checks, provider insertion/deletion, and inbox import helpers.
- `SpamRuleHelper.kt` — normalization, rule compilation, and message-body matching.
- `PreferencesManager.kt` — rule and inspection-history persistence through SharedPreferences/JSON.
- `MainActivity.kt` — Compose UI and role/notification permission flow.

## Target logical boundaries

The following are proposed boundaries, not claims about existing modules:

1. **domain**
   - Rule entities, match results, action outcomes, precedence policy.
   - No Android framework dependencies.
2. **filtering**
   - Sender matcher, body matcher, normalization, rule composition.
   - Deterministic and independently unit-testable.
3. **platform-sms**
   - Broadcast adapters, default-role capability checks, Telephony provider operations.
   - All privileged operations behind explicit interfaces.
4. **persistence**
   - Durable rules, allowlist, event history, schema migrations.
5. **app-ui**
   - Compose screens, onboarding, permission explanations, accessibility.
6. **diagnostics**
   - Structured, privacy-safe event codes; no raw message body or full phone number by default.

## Filtering contract (proposal)

- Evaluate allowlist/explicit exceptions first, according to a documented precedence rule.
- Evaluate sender and body engines independently.
- Combine their boolean outcomes only through an explicit per-rule or policy-level `AND`/`OR` operator.
- Return a structured decision containing matched rule IDs, matched dimensions, selected action, and explanation code.
- Separate **decision** from **execution**: a match does not prove that a platform action succeeded.
- Keep action outcomes distinct: `MATCHED`, `SUPPRESSION_ATTEMPTED`, `SUPPRESSED`, `PROVIDER_DELETE_ATTEMPTED`, `PROVIDER_DELETE_VERIFIED`, `NOT_ALLOWED`, `FAILED`.

The exact allowlist precedence and default AND/OR policy remain product decisions and must be approved before implementation.

## Critical design risks

- Android SMS role and permission changes across OS versions.
- Duplicate broadcasts and multipart message assembly.
- Sender identity normalization and short-code/alphanumeric sender IDs.
- Unicode normalization, especially Persian ZWNJ (U+200C), Arabic/Persian digits, combining marks, and confusables.
- Regex denial-of-service / unbounded matching cost.
- Persistence integrity after process death and large history volumes.
- Provider deletion identity: sender/time-window matching can target the wrong row.
- OEM and carrier differences.

## Dependency and SDK policy

Do not update Android Gradle Plugin, Kotlin, Compose, or target SDK blindly. First establish a reproducible baseline build, inspect dependency advisories, then update in small steps with regression tests and device validation.
