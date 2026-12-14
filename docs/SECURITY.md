# Security and Privacy Requirements

## Data handling

- Keep SMS content on-device by default.
- Do not transmit message bodies, sender identifiers, or contact data without a separately approved feature, explicit informed consent, and documented retention/deletion policy.
- Do not include raw SMS content or full phone numbers in ordinary logs, crash reports, analytics, screenshots, or public Issues.
- Use synthetic messages and redacted identifiers in tests and bug reports.
- Define retention and user deletion behavior for local inspection history.

## Android platform security

- Request sensitive permissions only when needed and explain their purpose.
- Request the default SMS role only for capabilities that require it; do not make a misleading promise if declined.
- Audit receiver/service export flags, intent filters, permissions, and input validation.
- Use only public Android APIs and documented role/provider contracts.
- Treat broadcasts and provider content as untrusted input.
- Ensure background work is bounded and resilient to process termination.

## Filtering safety

- Regex evaluation must have a bounded execution strategy or a restricted safe syntax.
- Normalize text deliberately; do not silently strip meaningful Persian/Arabic characters.
- Avoid destructive actions on ambiguous sender/message identity.
- Require explicit confirmation for bulk destructive operations.

## Release security checklist

- Dependency and license review.
- Secret scanning and repository-history review.
- Manifest and exported-component audit.
- Data-flow and logging review.
- Threat-model update for new permissions or network functionality.
- Privacy policy and store disclosure review before public distribution.
