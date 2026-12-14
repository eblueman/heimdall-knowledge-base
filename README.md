# Heimdall — Product & Engineering Knowledge Base

This repository is the authoritative knowledge base for the Heimdall Android application.
The application source code is maintained separately in `eblueman/heimdall`.

## Repositories

- **Application source:** `https://github.com/eblueman/heimdall` (reference/source repository; inspect its current ownership and permissions before migration).
- **Knowledge base:** `https://github.com/eblueman/heimdall-knowledge-base` (created and verified as a public repository).

Both repositories have been created and verified as public. This repository contains the initial documentation baseline; its technical observations remain preliminary until revalidated against pinned source commits.

## Product at a glance

Heimdall is an on-device Android SMS spam shield. Its current documented direction is inbound SMS inspection and filtering, with pre-storage suppression available only when Heimdall is the device's default SMS application. When another app owns the SMS role, Heimdall cannot promise that a message will be prevented from being stored or removed from that other app's SMS database.

The project is Kotlin-based and uses Jetpack Compose. Current implementation facts and gaps are recorded with evidence status; they must be revalidated against the exact source commit before implementation or release decisions.

## Working principles

1. Security, privacy, correctness, and recoverability take precedence over feature count.
2. Do not describe a feature as complete without test evidence.
3. Distinguish observed implementation, documented behavior, assumptions, and proposals.
4. Use small GitHub Issues, feature branches, reviewed pull requests, and CI quality gates.
5. Keep user message content and phone numbers out of ordinary logs and public issue reports.
6. Treat Android default-SMS-role requirements and Google Play policy as product constraints, not implementation details.

## Knowledge map

- `docs/PRODUCT_VISION.md` — product scope and non-goals.
- `docs/FEATURES.md` — evidence-based feature inventory.
- `docs/ARCHITECTURE.md` — current architecture observations and target boundaries.
- `docs/ROADMAP.md` — staged delivery plan.
- `docs/QUALITY_ASSURANCE.md` — acceptance, test strategy, and release gates.
- `docs/SECURITY.md` — privacy and security requirements.
- `docs/benchmarks/COMPETITOR_RESEARCH.md` — benchmark method and research backlog.
- `docs/adr/0001-repository-and-project-governance.md` — repository separation decision.

## Status vocabulary

`Planned` · `In Progress` · `Implemented` · `Tested` · `Accepted` · `Blocked`

`Implemented` means code exists. `Tested` requires recorded test evidence. `Accepted` requires the agreed acceptance criteria to pass on supported environments.
