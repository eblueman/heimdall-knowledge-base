# Roadmap

All work starts as a GitHub Issue with scope, risk, acceptance criteria, and test plan. No milestone is considered complete without evidence.

## Phase 0 — Repository and build baseline
- Confirm source repository ownership, license, default branch, latest commit, and permissions.
- Pin a source commit and capture a file/feature inventory.
- Run a clean debug/release build and existing tests.
- Record Gradle, AGP, Kotlin, SDK, dependency, and device matrix.
- Establish CI and branch protection in the new code repository.

Exit criteria: reproducible build and a baseline report linked to a commit.

## Phase 1 — Filtering specification and domain model
- Specify sender-number normalization and matching modes.
- Specify body matching modes and Unicode policy.
- Define allowlist precedence and AND/OR truth table.
- Define stable rule IDs, rule ordering, and action result model.
- Add unit tests before integrating Android broadcasts.

Exit criteria: approved specification and passing domain/filter unit tests.

## Phase 2 — Platform capability and role UX
- Replace automatic startup role prompting with contextual, user-initiated onboarding.
- Make observer mode limitations explicit.
- Handle role revoked/granted while app is running and after reboot.
- Validate notification permission behavior on supported API levels.

Exit criteria: role/permission state machine tests and real-device evidence.

## Phase 3 — Reliable message handling and deletion
- Validate multipart inbound assembly and duplicate delivery handling.
- Improve message identity and idempotency.
- Restrict provider mutations to supported role/permission states.
- Verify deletion by rereading the provider; record exact result/error.
- Test process death, reboot, provider errors, and role changes.

Exit criteria: no false success states; device tests demonstrate each claimed action.

## Phase 4 — Persistence and diagnostics
- Assess SharedPreferences JSON limits and crash consistency.
- Select a durable storage design based on measured needs.
- Add migrations, backup/restore strategy for app-owned data, and privacy-safe diagnostics.

Exit criteria: migration tests and recovery tests.

## Phase 5 — Security, performance, and accessibility
- Threat model sensitive SMS data and exported components.
- Review dependencies, permissions, manifest, and Play policy eligibility.
- Bound regex evaluation and benchmark worst-case inputs.
- Test RTL, Persian text, TalkBack, large fonts, and battery impact.

Exit criteria: security review and documented performance/accessibility results.

## Phase 6 — Beta and stable release
- Run a device/API/carrier matrix.
- Publish release notes, privacy disclosures, known limitations, and rollback plan.
- Use semantic versioning and immutable tags.
- Release gradually and monitor crash/ANR and user feedback.

Exit criteria: all release gates in `QUALITY_ASSURANCE.md` pass.
