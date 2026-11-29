# Adopt Vitest Port Contract Tests and One-Command Self-Hosted Docker Compose

* **Status:** Accepted
* **Date:** 2026-11-29
* **Decision Makers:** Fernando (Design Lead), AI Architecture Workshop
* **Supersedes:** N/A (Extends [ADR-003](003-use-docker-compose-for-deployment.md) and [ADR-008](008-implement-comprehensive-testing-strategy.md))
* **Amended By:** N/A

## Summary

| | |
| :--- | :--- |
| **Decision** | Require a shared Vitest contract test suite for every infrastructure port (`StoragePort`, `EmailPort`, `AuthPort`) and provide a root `docker-compose.yml` for one-command self-hosting (app + PostgreSQL + local uploads volume + `/api/health`), while keeping Pino structured logging (`ADR-018`) and deferring external telemetry stacks. |
| **Why** | Prevents AI coding agents from introducing behavioral drift between local/stub and cloud adapters without adding new test dependencies, and delivers true zero-DevOps self-hosting for non-profits. |
| **Scope** | `tests/integration/contracts/**`, `packages/modules/*/src/infrastructure/**`, root `docker-compose.yml`, `/api/health` endpoint. |
| **Enforced by** | `npm test` (Vitest contract suites in CI) and Docker Compose healthcheck verification. |
| **Main trade-off** | Minor upfront effort (~50–80 lines of reusable Vitest contract assertions per port) and maintaining a root self-hosting compose file alongside the local DB compose file. |

## Context and Problem Statement

Our architecture relies heavily on **Ports & Adapters** with multiple implementations per port (e.g., `LocalFileStorageAdapter` + `SupabaseStorageAdapter` in [ADR-025](025-adopt-standard-postgresql-and-dual-storage-adapters.md), stub + Resend for `EmailPort`, and Better Auth behind `AuthPort` in [ADR-024](024-adopt-better-auth-with-ownership-authorization.md)). With 1 human developer supervising AI coding agents, writing separate ad-hoc unit tests per adapter creates a high risk of **adapter drift** (where local/E2E tests pass while the cloud adapter behaves differently in production).

Additionally, our current repository only includes `apps/backend/docker-compose.yml` for local PostgreSQL, lacking a turnkey one-command `docker compose up` deployment for non-profit organizers who want to self-host SessioFlow without DevOps expertise.

**Decision Drivers:**
*   **AI & Agentic Ergonomics (AX):** Automated, deterministic guardrails so 1 developer can safely delegate adapter work to AI agents.
*   **Zero New Tooling Bloat:** Reuse Vitest, Playwright, `ts-archunit`, GitHub Actions, and Pino (`$0/month`).
*   **Turnkey Self-Hosting (D3):** A non-profit organizer must be able to launch the full app + database + local storage with a single `docker compose up` command.

## Considered Options

*   Keep Current Testing & Deployment Suite As-Is
*   Current Suite + Vitest Port Contract Tests + One-Command Self-Hosted Docker Compose
*   Lightweight PR Pipeline (Unit/Arch Only, Manual E2E)

## Decision Outcome

**Chosen Option:** "Current Suite + Vitest Port Contract Tests + One-Command Self-Hosted Docker Compose"

**Justification:**
A shared Vitest contract test function (e.g., `runStoragePortContractTests(createAdapter)`) introduces zero new dependencies while guaranteeing that every adapter implementing a port satisfies the exact same behavioral contract (return values, idempotency, error types). Providing a root `docker-compose.yml` with app + PostgreSQL + mounted local uploads volume + `/api/health` directly fulfills the product vision's self-hosting promise. Keeping Pino structured JSON logs with `AsyncLocalStorage` correlation IDs ([ADR-018](018-implement-observability-for-debugging.md)) avoids unnecessary multi-container observability overhead (OTel/Grafana/Sentry remain deferred).

### Principles and Scope

| Aspect | Definition |
| :--- | :--- |
| Applies to | Every external-I/O port (`StoragePort`, `EmailPort`, `AuthPort`) and self-hosted deployment artifacts |
| Does not apply to | Pure domain Value Objects/Entities (covered by standard unit tests) |
| Principle | Every port with interchangeable adapters owns one canonical Vitest contract test suite that every adapter implementation must pass; self-hosting requires a single `docker compose up` entrypoint. |
| Allowed exceptions | Cloud-vendor adapters requiring live credentials run their contract suite against a local mock/emulator in offline CI and optionally against a live test bucket in scheduled/manual CI. |

### Enforceable Rules

These rules are the source of the architecture tests. Every rule needs a verifier. A rule with no automated verifier must say `— manual review` and justify why.

| # | Rule | Applies to | Verified by | Failure signal |
| :---: | :--- | :--- | :--- | :--- |
| R1 | Every external port (`StoragePort`, `EmailPort`, `AuthPort`) must have a reusable Vitest contract test function invoked by each of its adapters | `tests/integration/contracts/**` | `npm test` (Vitest) in GitHub Actions CI | CI test job fails |
| R2 | Root `docker-compose.yml` must start app + PostgreSQL + local storage volume with a working `/api/health` healthcheck | `docker-compose.yml`, `/api/health` | CI smoke check / `docker compose config` + healthcheck test | CI build/smoke check fails |
| R3 | Application logging must use `@sessioflow/shared-logging` (Pino) with correlation IDs rather than `console.log` | `apps/**` (automated) and `packages/**` (manual) | `npm run lint` (`no-console`) for `apps/**`; — manual review for `packages/**` (`xo` does not lint `packages/**` yet) | Lint fails in `apps/**` / PR review comment in `packages/**` |
| R4 | New external observability SaaS/containers (OTel/Grafana/Sentry) require revisiting the Deferred trigger before adoption | Repository-wide | — manual review (architectural scope check during PR review) | PR review comment |

### Consequences

*   **Positive:** Eliminates silent behavioral drift between local/stub and cloud adapters; zero new testing libraries; future adapters (e.g., Cloudflare R2 or SMTP) are verified automatically against existing contracts; turnkey one-command self-hosting for non-profits; keeps RAM footprint low by sticking with Pino.
*   **Negative:** Requires maintaining ~50–80 lines of contract assertions per port and keeping root `docker-compose.yml` aligned with environment variables.
*   **Risks:** See the table below.

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| Cloud adapter contract tests skipped because CI lacks live vendor secrets | Cloud-only regressions go unnoticed until deploy | Run cloud adapter contract tests against lightweight HTTP mocks/emulators in PR CI, and optionally against live free-tier sandboxes before release |
| Root `docker-compose.yml` drifts from `apps/backend/docker-compose.yml` | Broken self-hosting experience | Validate `docker compose config` and `/api/health` in GitHub Actions CI |
| Lack of proactive crash alerts without Sentry | Errors noticed only when inspecting container logs | Acceptable for Wave 1 single-conference scale; revisit trigger documented in Workshop Canvas |

### 🤖 AI & Agentic Ergonomics (AX)

* **LLM Corpus Alignment:** High (>80%)

| Expected Agent Bias | Automated Guardrail |
| --- | --- |
| Agents write adapter-specific tests with inconsistent edge-case assertions | Shared `run<Port>ContractTests()` Vitest suite imported by every adapter test file |
| Agents use `console.log` for debugging instead of Pino | `npm run lint` (`no-console`) |
| Agents add new required env vars without updating Docker Compose | `docker compose config` + `.env.example` check in CI |

* **Supervision & Guardrail Tax:** Low — uses standard Vitest, Playwright, Docker Compose, GitHub Actions, and Pino already present in the repository.

## Pros and Cons of the Options

### Comparison at a Glance

| Criterion | Keep Current Testing & Deployment Suite As-Is | Current Suite + Vitest Port Contract Tests + One-Command Self-Hosted Docker Compose | Lightweight PR Pipeline (Unit/Arch Only, Manual E2E) |
| :--- | :--- | :--- | :--- |
| AI Agent Autonomy & Safety (D6) | High | Very High (prevents adapter drift) | Medium (risk of E2E regressions) |
| Self-Hosting Simplicity (D3) | Medium (only DB compose exists) | High (1-command full stack + `/api/health`) | Medium |
| `$0/month` Cost (D2) | High | High | High |
| Effort to adopt | None | Low | Low |

### Keep Current Testing & Deployment Suite As-Is

*   Good, because zero changes are required to existing CI and test structure.
*   Bad, because adapter behavior between local/stub and cloud implementations can silently diverge across AI-generated PRs.
*   Bad, because non-profits still lack a turnkey root `docker-compose.yml` to self-host the entire application.

### Current Suite + Vitest Port Contract Tests + One-Command Self-Hosted Docker Compose

*   Good, because Vitest contract tests require zero new dependencies and catch adapter divergence automatically.
*   Good, because a root `docker-compose.yml` + `/api/health` delivers the one-command self-hosting promise.
*   Good, because keeping Pino avoids extra observability containers and keeps RAM/cost minimal.
*   Bad, because each new port requires writing a small shared contract test suite (~50–80 lines).

### Lightweight PR Pipeline (Unit/Arch Only, Manual E2E)

*   Good, because PR CI runs faster.
*   Bad, because AI coding agents can ship changes that pass unit tests while breaking integrated Auth/CfP/Storage flows.

## Links

*   Extends [ADR-003: Use Docker Compose for Deployment](003-use-docker-compose-for-deployment.md)
*   Extends [ADR-008: Implement Comprehensive Testing Strategy](008-implement-comprehensive-testing-strategy.md)
*   Confirms [ADR-012: CI/CD with GitHub Actions](012-implement-ci-cd-with-github-actions.md) and [ADR-018: Observability for AI-Assisted Debugging](018-implement-observability-for-debugging.md)
*   Verifies [ADR-024](024-adopt-better-auth-with-ownership-authorization.md) and [ADR-025](025-adopt-standard-postgresql-and-dual-storage-adapters.md)
*   Inception context: [Product Vision & Boundaries](../inception/1-product-vision-and-boundaries.md), [Trade-off Board](../inception/2-tradeoffs.md)
*   Workshop record: [Architecture Kickoff Canvas](_workshop/architecture-canvas.md)
*   External docs: [Vitest Documentation](https://vitest.dev/), [Docker Compose Reference](https://docs.docker.com/compose/)
