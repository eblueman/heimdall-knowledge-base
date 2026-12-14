# Product Vision

## Vision

Build a dependable, privacy-first Android SMS spam shield that gives users precise control over unwanted messages without overstating what Android permits an application to do.

## Target users

- Android users who receive unwanted promotional, fraudulent, or otherwise undesired SMS.
- Users who need transparent sender-based and message-content-based filtering.
- Users who prefer on-device processing and predictable privacy boundaries.

## Product principles

1. **Privacy by default:** filtering should run on-device; message content and sender identifiers must not leave the device unless a separately approved feature explicitly requires it and the user consents.
2. **Honest capability reporting:** explain the difference between default SMS app mode and observer/limited mode.
3. **Deterministic filtering:** sender and body rules are independently understandable and testable, with explicit AND/OR composition.
4. **Safe destructive actions:** never claim a message was suppressed or deleted unless the platform operation and resulting state are verified.
5. **Accessible control:** rule creation, review, and exception handling must work with RTL languages, assistive technology, and large text.
6. **Resilience:** process restarts, duplicate broadcasts, permission changes, and provider failures must not corrupt rules or produce false success states.

## Initial scope

- Inbound SMS inspection and spam filtering.
- Independent sender-number and message-body rule engines.
- Explicit combination of sender and body outcomes using AND/OR logic.
- Allowlist/exception behavior with documented precedence.
- Local rule management and privacy-safe inspection history.
- Clear onboarding for Android SMS role and permission requirements.
- Reliable handling of platform limitations and recoverable errors.

## Out of scope until separately approved

- A complete replacement messaging client or feature-equivalent SMS/MMS inbox.
- Cloud analysis or remote transmission of message content.
- Claims of guaranteed blocking while another app owns the default SMS role.
- Unbounded or unrestricted regular-expression execution.
- Bulk destructive operations without explicit user intent and confirmation.

## Platform constraint

Android's default SMS role and associated permissions determine which SMS operations an app may perform. Heimdall can provide limited inspection/notification behavior when it is not the default SMS app, but it must not promise pre-storage suppression or authoritative deletion from another app's SMS provider in that mode.
