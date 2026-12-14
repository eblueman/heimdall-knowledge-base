# Quality Assurance and Acceptance

## Test layers

1. **Unit:** rule parsing, normalization, sender matching, body matching, AND/OR composition, allowlist precedence, result mapping.
2. **Integration:** persistence, migrations, receiver-to-domain adapters, provider adapters.
3. **UI:** onboarding, permission denial/retry, observer mode, rule editing, empty/error states, RTL and accessibility.
4. **Device:** real SIM delivery, default-role behavior, duplicate broadcasts, reboot/process death, OEM differences.
5. **Security/performance:** exported components, permission minimization, log redaction, regex worst cases, large rule/history sets.

## Minimum acceptance scenarios

- Exact sender match and non-match.
- Sender prefix/pattern match and malformed pattern.
- Body literal, phrase, case-insensitive, and regex match.
- Sender-only, body-only, AND, and OR outcomes.
- Allowlisted sender exception and explicit precedence.
- Persian/Arabic text with ZWNJ preserved or normalized only according to approved policy.
- Persian and Arabic digit handling according to approved policy.
- Invisible characters and Unicode confusables.
- Invalid and pathological regex patterns do not crash or stall the receiver.
- Default SMS role absent: UI never claims provider deletion or pre-storage prevention.
- Default SMS role present: suppression behavior is verified on each supported Android/device combination.
- Provider deletion is confirmed by rereading the provider; attempted deletion alone is not a pass.
- Duplicate delivery does not create duplicate history or repeated destructive actions.
- Process death/reboot does not corrupt rules or produce false success states.
- Logs and diagnostics do not expose message body or full phone numbers.

## Evidence record

Every test report must record:
- Test ID and linked Issue/PR.
- App version and Git commit SHA.
- Device model, Android version/API level, security patch where relevant.
- Carrier/SIM configuration for telephony tests.
- Preconditions, exact steps, expected result, actual result.
- `PASS`, `FAIL`, or `BLOCKED`.
- Sanitized logs/screenshots or other reproducible evidence.

## CI release gates

- Build succeeds from a clean checkout.
- Unit and integration tests pass.
- Static analysis and dependency vulnerability checks pass or have documented, approved exceptions.
- No secrets or personal message data in repository history.
- Manifest/permission changes reviewed.
- Release artifact is linked to a tag and CI run.
- Failed required checks block merge/release.
