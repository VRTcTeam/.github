# VRTcTeam

**Building VRTc — a provider-agnostic, polyglot Multi-Engine Research & Retrieval SDK.**

VRTc is designed around a Rust core runtime and consistent contracts for language SDKs, search and metasearch, crawling, fetching, browser rendering, extraction, indexing, retrieval, evidence verification, and research orchestration.

## Main project

### [VRTc-SDK](https://github.com/VRTcTeam/VRTc-SDK)

The primary SDK repository contains the implementation, specifications, research notes, roadmap, and development documentation.

**Architecture at a glance**

1. **Language SDKs** — idiomatic clients built around shared API and data contracts.
2. **Core runtime** — Rust-based lifecycle, configuration, registry, and execution foundations.
3. **Research orchestration** — planning, scheduling, jobs, and execution graphs.
4. **Engine subsystems** — search, metasearch, frontier/scheduler, fetching, crawling, rendering, extraction, indexing, retrieval, and verification.
5. **Adapters and infrastructure** — optional providers, storage, queues, and integrations.

## Project principles

- **VRTc-owned core:** external providers are optional integrations, not mandatory foundations.
- **Provider-agnostic contracts:** engines and adapters integrate through stable interfaces.
- **Polyglot by design:** language clients share canonical API and data contracts.
- **Composable execution:** subsystems can be used independently or orchestrated together.
- **Free-first and self-hostable:** local components should remain viable defaults; external services may have separate costs and terms.
- **Responsible retrieval:** respect authorization, access policies, rate limits, privacy, and service terms.

## Development and contributions

The SDK repository is the source of truth for current implementation status and contribution guidance. Before proposing changes:

- Read the relevant architecture specification and module documentation.
- Distinguish implemented capabilities from planned work.
- Include focused tests and document assumptions, compatibility limits, and policy implications.
- Keep provider-specific behavior inside adapters rather than coupling it to core contracts.

## Licensing

Refer to the `LICENSE` file in each repository for its applicable terms. Third-party dependencies and integrations retain their own licenses, notices, and service conditions.

---

VRTc is an evolving engineering project. Repository documentation takes precedence over summaries on this organization profile.
