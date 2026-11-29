# Architecture Kickoff Canvas

* **Project:** `SessioFlow` (Architecture Review & Evolution — Option B)
* **Date:** `2026-11-29`
* **Status:** `✅ Completed`
* **Facilitated From:** [`docs/inception/1-product-vision-and-boundaries.md`](../../inception/1-product-vision-and-boundaries.md), [`docs/inception/2-tradeoffs.md`](../../inception/2-tradeoffs.md), [`docs/inception/8-mvp-canvas-definition.md`](../../inception/8-mvp-canvas-definition.md), and existing ADR catalog [`docs/adr/README.md`](../README.md)
* **Participants / Decision Makers:** `Fernando (1 Developer / Design Lead) + AI Coding Agents (Implementation)`

---

## 1. Architectural Drivers & Constraints

*Prioritized forces that every technical decision in this workshop must satisfy.*

| # | Driver / Constraint | Priority | Detail / Measurable Target |
| :--- | :--- | :---: | :--- |
| D1 | **Team & Skills** | High | 1 human developer guiding design & architecture; AI coding agents handle primary implementation and maintenance. |
| D2 | **Budget & Infrastructure** | High | **`$0/month` total hosting cost** (self-hosted or `$0` free-tier SaaS). Accepting temporary vendor lock-in for free tiers is viable **only if** isolated behind Ports & Adapters so we can swap providers or self-host later. |
| D3 | **Scale & Performance** | Medium | Single-conference self-hosted workload; lightweight web app; high-scale distributed infrastructure (k8s, microservices) explicitly out of scope. |
| D4 | **Time-to-Market / Delivery** | Medium | MVP Wave 1 ("CfP Launcher": Setup Conference, Auth, Speaker Profile, CfP Form), balancing delivery speed against clean modularity. |
| D5 | **Architecture & Longevity** | High | **Modularity prioritized.** Clear bounded contexts, decoupled infrastructure, and long-term maintainability over quick-and-dirty coupling. |
| D6 | **AI & Agentic Ergonomics (AX)** | High | **AI-first build/maintenance workflow.** Patterns must balance high LLM corpus alignment against strict, machine-enforceable guardrails (types, linters, architecture tests) to keep 1-dev supervision sustainable. |
| D7 | **Security / Compliance** | Medium | Standard web security + GDPR hygiene for organizer/speaker PII; no payments or regulated health/legal data. |

---

## 2. Foundational Decision Backlog (By Pillar)

*Scope agreed by the team. **Day-1** items are debated and recorded as Structural ADRs (or Amendments to existing ADRs) now; **Deferred** items are explicitly parked with a revisit trigger to avoid premature over-engineering.*

| # | Pillar | Decision Topic | Scope | Status | Target ADR |
| :--- | :--- | :--- | :---: | :---: | :--- |
| 1 | **1. Style & Structure** | Modular architecture & AX guardrail balance (DDD, CQRS, Factory DI, `ts-archunit`, dual `apps/frontend` + `apps/backend` monorepo) | Day-1 | ✅ Decided | Confirmed `ADR-009` / `015` / `016` / `019` / `021` / `023` |
| 2 | **2. Stack & Runtime** | Core web stack confirmation (TypeScript Strict, Next.js, Tailwind CSS, shadcn/ui) | Day-1 (Quick Confirm) | ✅ Decided | Confirmed `ADR-001` / `010` / `013` / `014` |
| 3 | **3. Data & Persistence** | `$0/month` DB, file storage & email strategy (free-tier SaaS vs self-hosted) behind Ports & Adapters; Drizzle & transaction strategy | Day-1 | ✅ Decided | [`ADR-025`](../025-adopt-standard-postgresql-and-dual-storage-adapters.md) |
| 4 | **4. API & Contracts** | API style, contract sharing (`@sessioflow/api-definitions`), domain purity (`ADR-007-01`) & frontend-backend decoupling (`ADR-022`) | Day-1 | ✅ Decided | Confirmed `ADR-006` / `007-01` / `020` / `022` |
| 5 | **5. Auth & Security** | Authentication & authorization behind a clean Auth Port (evaluating leaky-abstraction risk across Auth0, Supabase Auth, or self-hosted auth) | Day-1 | ✅ Decided | [`ADR-024`](../024-adopt-better-auth-with-ownership-authorization.md) |
| 6 | **6. Quality & Delivery** | AI-agent guardrail pipeline (Vitest, Playwright, `ts-archunit`, xo/Prettier, Docker Compose self-hosting, Pino observability) | Day-1 | ✅ Decided | [`ADR-026`](../026-adopt-port-contract-tests-and-one-command-self-hosting.md) |
| 7 | **Deferred** | Distributed caching (Redis) | Deferred | ⏸ Deferred | — |
| 8 | **Deferred** | External message broker (Kafka / RabbitMQ) & standalone microservice split | Deferred | ⏸ Deferred | — |
| 9 | **Deferred** | Full external telemetry stack (OpenTelemetry collector / Grafana / Sentry SaaS) | Deferred | ⏸ Deferred | — |
| 10 | **Deferred** | OpenAPI 3.1 spec generation from Zod schemas | Deferred | ⏸ Deferred | — |

---

## 3. Facilitated Debate Log

*Summary of each debated pillar, options evaluated, team consensus, and resulting ADR.*

### Pillar 1: Architecture Style & Code Organization
* **Options Debated:** `Option A (Keep Full Tactical DDD + CQRS + Factory DI + Dual Monorepo + ts-archunit)` vs `Option B (Pragmatic Hexagonal Modular Monolith / 1 Next.js App)` vs `Option C (Feature-First Vertical Slices)`
* **Key Trade-offs Discussed:** Rigor of CQRS/Value Objects/Factory DI pays off as a safety net for 1 human dev supervising AI agents; dual monorepo (`apps/frontend` + `apps/backend`) intentionally retained; automated architecture tests (`check:arch` + `ts-archunit`) are non-negotiable.
* **Team Decision:** `Option A — Keep Full Tactical DDD + CQRS + Factory DI + Dual Monorepo + Automated Architecture Tests`
* **AX Impact:** `High supervision/guardrail tax (🔴) — explicitly accepted and offset via non-negotiable automated guardrails (check:arch + ts-archunit)`
* **Recorded In:** Confirmed existing [`ADR-009`](../009-adopt-domain-driven-design-structure.md), [`ADR-015`](../015-adopt-cqrs-pattern.md), [`ADR-016`](../016-dependency-injection-strategy-for-nextjs.md), [`ADR-019`](../019-use-ts-archunit-for-architecture-testing.md), [`ADR-021`](../021-adopt-domain-module-structure-convention.md), [`ADR-023`](../023-comprehensive-monorepo-structure-update.md)

### Pillar 3: Data, Persistence, Storage & Email
* **Options Debated:** `Option A (Free-Tier Cloud behind Ports)` vs `Option B (100% Self-Hosted Docker)` vs `Option C (Hybrid Local+Cloud Adapters via container.ts)`
* **Key Trade-offs Discussed:** Standard PostgreSQL via `DATABASE_URL` avoids Supabase-proprietary lock-in (works with Docker PG and any `$0` free-tier PG); Resend free tier solves email deliverability behind `EmailPort`; Local + Supabase Storage pair behind `StoragePort` keeps dev/E2E/self-hosting zero-dependency while supporting `$0` stateless cloud deployment.
* **Team Decision:** `Standard PostgreSQL + Drizzle ORM (ADR-017) + Resend behind EmailPort + Local & Supabase Storage pair (3b) behind StoragePort, wired via env vars in container.ts`
* **AX Impact:** `Medium (🟡) — Ports & Adapters enforced via check:arch + shared contract tests per port to prevent adapter drift`
* **Recorded In:** Confirm [`ADR-011-01`](../011-01-use-resend-email-amendment-optional-abstraction.md), [`ADR-017`](../017-use-drizzle-orm-with-ddd-transactions.md); generated [`ADR-025`](../025-adopt-standard-postgresql-and-dual-storage-adapters.md)

### Pillar 5: Auth & Security
* **Options Debated:** `Option A (Auth0 Free Tier behind AuthPort)` vs `Option B (Self-Hosted Library over PG + Drizzle: Better Auth vs Auth.js)` vs `Option C (Custom DDD Magic Link)`
* **Key Trade-offs Discussed:** Auth0 breaks zero-account self-hosting and adds E2E friction/leaky OAuth abstractions; Auth.js core team merged into Better Auth (Auth.js in maintenance mode); Better Auth offers native Drizzle support, official `magicLink` plugin wired to `EmailPort`, framework-agnostic support for both `apps/frontend` and `apps/backend`, and clean plugin path for future OAuth/2FA. Wave 1 authorization uses explicit ownership checks in `application/` + `domain/` instead of premature RBAC engines.
* **Team Decision:** `Option B (Better Auth with magicLink plugin over PostgreSQL + Drizzle + EmailPort, isolated behind AuthPort) + explicit ownership-based authorization in application/domain layers`
* **AX Impact:** `Low-Medium (🟢-🟡) — strict TypeScript API isolated inside infrastructure/adapter; check:arch prevents Better Auth imports in domain/application; ownership checks are pure unit-testable domain logic`
* **Recorded In:** Generated [`ADR-024`](../024-adopt-better-auth-with-ownership-authorization.md) (supersedes Auth0 recommendation in [`ADR-002-03`](../002-03-use-supabase-analysis-auth-strategy.md) & [`ADR-004-01`](../004-01-implement-magic-link-authentication-amendment-ddd-abstraction.md))

### Pillar 4: API, Contracts & Validation
* **Options Debated:** `Option A (REST + @sessioflow/api-definitions Zod boundary + Pure Domain VOs + Type Decoupling)` vs `Option B (Option A + OpenAPI generation Day-1)` vs `Option C (tRPC + REST)`
* **Key Trade-offs Discussed:** REST `/api/v1/*` keeps a single API surface ready for public integrations; double validation gives immediate UX feedback in the frontend (Zod) plus strict HTTP boundary validation (Zod) and pure domain invariants (Value Objects); OpenAPI spec generation is deferred until a mobile client or external integrators need it.
* **Team Decision:** `Option A — Confirm REST /api/v1/*, @sessioflow/api-definitions (Zod boundary), pure domain Value Objects, and frontend-backend type decoupling; defer OpenAPI generation`
* **AX Impact:** `Medium (🟡) — already enforced mechanically via check:arch and ts-archunit (no Zod in domain, no internal module imports in UI)`
* **Recorded In:** Confirmed existing [`ADR-006`](../006-use-restful-api-design.md), [`ADR-007`](../007-use-zod-for-validation.md), [`ADR-007-01`](../007-01-use-zod-validation-amendment-domain-purity.md), [`ADR-020`](../020-use-api-schema-package-pattern-for-contract-definition.md), [`ADR-022`](../022-accept-frontend-backend-type-decoupling-strategy.md)

### Pillar 6: Quality, Testing, Observability & Delivery
* **Options Debated:** `Option A (Keep current suite as-is)` vs `Option B (Current suite + Vitest Port Contract Tests + 1-command self-hosted Docker Compose with /api/health)` vs `Option C (Lightweight PR pipeline)`
* **Key Trade-offs Discussed:** Vitest contract test suites per port (`StoragePort`, `EmailPort`, `AuthPort`) require zero new dependencies and prevent AI agents from drifting between local/stub and cloud adapters; 1-command self-hosted Docker Compose fulfills the zero-DevOps non-profit goal; Pino JSON structured logs + correlation IDs suffice for a single-process monolith (OTel/Grafana/Sentry stay deferred).
* **Team Decision:** `Option B — Keep Vitest + Playwright + ts-archunit + GitHub Actions + Pino, and add Vitest contract tests per port + 1-command self-hosted Docker Compose with /api/health`
* **AX Impact:** `Low (🟢) — standard tooling with automated contract verification preventing adapter divergence across AI-generated PRs`
* **Recorded In:** Confirm [`ADR-012`](../012-implement-ci-cd-with-github-actions.md), [`ADR-018`](../018-implement-observability-for-debugging.md); generated [`ADR-026`](../026-adopt-port-contract-tests-and-one-command-self-hosting.md)

### Pillar 2: Language, Runtime & Core Frameworks
* **Options Debated:** `Option A (Keep TypeScript Strict + Next.js App Router + Tailwind CSS + shadcn/ui)` vs `Option B (Separate SPA Vite/React + Hono/Fastify)`
* **Key Trade-offs Discussed:** Single deployable build/container, maximum LLM corpus alignment (🟢) and lowest guardrail tax (🟢), zero migration cost.
* **Team Decision:** `Option A — Confirm TypeScript Strict, Next.js App Router, Tailwind CSS, and shadcn/ui`
* **AX Impact:** `Low (🟢) — all four ADRs have High LLM corpus alignment and Low guardrail tax`
* **Recorded In:** Confirmed existing [`ADR-001`](../001-use-nextjs-as-frontend-framework.md), [`ADR-010`](../010-use-tailwind-css-for-styling.md), [`ADR-013`](../013-adopt-typescript-with-strict-mode.md), [`ADR-014`](../014-use-shadcn-ui-for-components.md)

---

## 4. Deferred Decisions & Revisit Triggers

*Decisions intentionally postponed (YAGNI) so the team does not over-engineer Day 1.*

| Topic | Why Deferred | Revisit Trigger |
| :--- | :--- | :--- |
| **Redis / distributed caching** | Single-conference traffic fits comfortably in self-hosted PostgreSQL | When p95 read latency > 300ms or DB CPU sustained > 60% |
| **External event broker (Kafka/RabbitMQ) & microservice extraction** | Modular monolith + in-process domain events / DB-backed outbox is sufficient for MVP and keeps self-hosting trivial | When independent scaling of a bounded context is proven necessary or >1k async events/sec |
| **External observability SaaS / OTel stack** | Structured JSON logs (Pino) + container logs keep self-hosting at `$0` and zero extra containers | When debugging production multi-node deployments requires distributed tracing |
| **OpenAPI 3.1 spec generation from Zod** | Not needed for MVP Wave 1 internal web UI; `@sessioflow/api-definitions` already provides shared typed contracts | When opening the public API to external integrators or starting a mobile app client |
