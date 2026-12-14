# ADR-0001: Separate Application Source and Knowledge Base Repositories

- Status: Proposed (repository creation pending)
- Date: 2026-12-14

## Context

The project needs independent version control for Android application code and durable product/engineering knowledge. The original source repository is a reference baseline; project governance requires traceable decisions, reviewed changes, and evidence-based acceptance.

## Decision

Create two public repositories under the `eblueman` account:

1. `eblueman/heimdall` — application source and executable tests.
2. `eblueman/heimdall-knowledge-base` — product requirements, architecture, ADRs, roadmap, quality/security policy, and benchmark evidence.

The original `monkeyscript/heimdall` repository remains the upstream/reference source until ownership, fork/import strategy, and licensing are verified. Preserve Apache-2.0 notices and attribution if code is copied or forked.

## Consequences

- Issues and PRs in the code repository own implementation work.
- Knowledge changes are reviewed alongside affected code changes or linked by Issue/PR.
- Feature IDs should be stable across both repositories.
- Do not mark the repositories as created until GitHub confirms their URLs and visibility.
- This ADR must be changed to `Accepted` only after both repositories exist and their settings are verified.
