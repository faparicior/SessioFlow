# Adopt Standard PostgreSQL and Dual Local/Cloud Storage Adapters

* **Status:** Accepted
* **Date:** 2026-11-29
* **Decision Makers:** Fernando (Design Lead), AI Architecture Workshop
* **Supersedes:** N/A (Refines [ADR-002-01](002-01-use-supabase-amendment-ddd-abstraction.md) and [ADR-005-01](005-01-use-supabase-storage-amendment-ddd-abstraction.md))
* **Amended By:** N/A

## Summary

| | |
| :--- | :--- |
| **Decision** | Target standard PostgreSQL via `DATABASE_URL` with Drizzle ORM (no Supabase-proprietary DB features), keep Resend behind `EmailPort`, and provide a dual `LocalFileStorageAdapter` + `SupabaseStorageAdapter` pair behind `StoragePort` selected via `STORAGE_DRIVER` in `container.ts`. |
| **Why** | Guarantees `$0/month` operation both in 100% self-hosted Docker deployments and stateless cloud free tiers (Neon/Supabase + Resend) while enabling offline local dev and E2E testing without cloud credentials. |
| **Scope** | `packages/shared/database`, `packages/modules/*/src/infrastructure/**`, `packages/modules/*/src/container.ts`. |
| **Enforced by** | `check:arch`, `ts-archunit`, and shared Vitest contract tests per port ([ADR-026](026-adopt-port-contract-tests-and-one-command-self-hosting.md)). |
| **Main trade-off** | Maintaining two thin storage adapters (`local` and `supabase`) instead of one, mitigated by shared contract tests. |

## Context and Problem Statement

Earlier ADRs ([ADR-002-01](002-01-use-supabase-amendment-ddd-abstraction.md), [ADR-005-01](005-01-use-supabase-storage-amendment-ddd-abstraction.md), [ADR-011-01](011-01-use-resend-email-amendment-optional-abstraction.md)) chose Supabase PostgreSQL, Supabase Storage, and Resend behind DDD abstractions. While `$0/month` cloud free tiers remain valuable for stateless deployments, relying on Supabase-specific database features (such as RLS policies tied to Supabase Auth) or requiring cloud storage credentials in local development conflicts with our self-hosting goal and breaks offline E2E testing for AI agents. Additionally, Supabase free-tier databases pause after 7 days of inactivity, which is risky for seasonal community conferences.

**Decision Drivers:**
*   **`$0/month` Dual Viability:** Must run at `$0/month` both on self-hosted Docker Compose and on cloud free tiers (e.g., Neon/Supabase PG + Supabase Storage + Resend).
*   **Zero Proprietary Database Lock-in:** Switching between Docker PostgreSQL, Neon, Supabase PG, or any managed PostgreSQL must require changing only `DATABASE_URL`.
*   **Reliable Transactional Email Deliverability:** Magic Links and speaker notifications must not land in spam folders.
*   **Offline Dev & E2E Autonomy (AX):** AI coding agents must be able to run full dev and Playwright E2E suites without internet access or external cloud API keys.

## Considered Options

*   Free-Tier Cloud Only behind Ports (Supabase PG + Supabase Storage + Resend)
*   100% Self-Hosted Only (Docker PG + Local FS + Self-Hosted SMTP)
*   Standard PostgreSQL + Resend EmailPort + Dual Local/Supabase StoragePort via container.ts

## Decision Outcome

**Chosen Option:** "Standard PostgreSQL + Resend EmailPort + Dual Local/Supabase StoragePort via container.ts"

**Justification:**
Standard PostgreSQL accessed strictly through Drizzle ORM and `DATABASE_URL` eliminates vendor lock-in and lets organizers choose Docker PostgreSQL or any `$0` PostgreSQL free tier (Neon, Supabase, etc.) without code changes. Resend behind `EmailPort` (with a local/stub adapter for dev and E2E) solves email deliverability at `$0/month` (3,000 emails/month free). For speaker profile photos and file uploads, providing both `LocalFileStorageAdapter` (`STORAGE_DRIVER=local`) and `SupabaseStorageAdapter` (`STORAGE_DRIVER=supabase`) behind `StoragePort` gives zero-config self-hosting and offline E2E testing while supporting `$0` stateless cloud deployments via a single environment variable in `container.ts`.

### Principles and Scope

| Aspect | Definition |
| :--- | :--- |
| Applies to | `packages/shared/database/**`, `packages/modules/*/src/infrastructure/**`, `packages/modules/*/src/container.ts` |
| Does not apply to | Domain entities, Value Objects, and CQRS handlers (which depend only on port interfaces) |
| Principle | All external persistence, storage, and email I/O sits behind domain port interfaces; adapter selection happens exclusively in `container.ts` via environment variables. |
| Allowed exceptions | None — no direct Supabase, Resend, or `node:fs` storage calls outside `infrastructure/`. |

### Enforceable Rules

These rules are the source of the architecture tests. Every rule needs a verifier. A rule with no automated verifier must say `— manual review` and justify why.

| # | Rule | Applies to | Verified by | Failure signal |
| :---: | :--- | :--- | :--- | :--- |
| R1 | `domain/**` and `application/**` must never import `@supabase/supabase-js`, `resend`, or `drizzle-orm` | `packages/modules/*/src/{domain,application}/**` | `npm run check:arch` and `ts-archunit` | CI / arch test fails |
| R2 | Drizzle migrations and schemas must use standard PostgreSQL SQL without Supabase-only extensions (`auth.users`, proprietary RLS) | `packages/shared/database/**` | Integration & E2E tests running against vanilla Docker PostgreSQL | `npm run db:migrate` / E2E fails |
| R3 | Both `LocalFileStorageAdapter` and `SupabaseStorageAdapter` must pass the shared `StoragePort` contract test suite | `infrastructure/storage/**` | Vitest `StoragePort` contract tests ([ADR-026](026-adopt-port-contract-tests-and-one-command-self-hosting.md)) | `npm test` fails |
| R4 | Adapter selection (`STORAGE_DRIVER`, `EMAIL_DRIVER`) must occur only in `container.ts` | `packages/modules/*/src/**` | — manual review (env-driven factory wiring checked in composition root PRs) | PR review comment |

### Consequences

*   **Positive:** True database portability via `DATABASE_URL`; zero cloud credentials required for dev, E2E, or self-hosted Docker Compose; `$0/month` stateless cloud option preserved; reliable Magic Link email delivery via Resend.
*   **Negative:** Slightly more infrastructure code (two thin ~50-line storage adapters instead of one); requires keeping both adapters compliant with the `StoragePort` contract.
*   **Risks:** See the table below.

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| Behavior drift between `LocalFileStorageAdapter` and `SupabaseStorageAdapter` | E2E passes locally but fails on cloud deployment | Enforce shared Vitest `StoragePort` contract tests ([ADR-026](026-adopt-port-contract-tests-and-one-command-self-hosting.md)) |
| Supabase Free Tier pauses inactive DB/Storage projects | Downtime between annual conference editions | Standard PG allows instant move to Neon or Docker PG via `DATABASE_URL`; `StoragePort` allows swapping to Cloudflare R2/S3 in <1 day |
| Resend free tier limit (3,000 emails/mo) exceeded by a large conference | Email delivery throttled | `EmailPort` allows adding a generic SMTP adapter (`nodemailer`) with zero domain changes |

### 🤖 AI & Agentic Ergonomics (AX)

* **LLM Corpus Alignment:** Medium (30-80%)

| Expected Agent Bias | Automated Guardrail |
| --- | --- |
| Agents import `@supabase/supabase-js` or `resend` directly in route handlers or use cases | `check:arch` and `ts-archunit` layer isolation rules |
| Agents update `LocalFileStorageAdapter` and forget to mirror behavior in `SupabaseStorageAdapter` | Shared Vitest `StoragePort` contract test suite ([ADR-026](026-adopt-port-contract-tests-and-one-command-self-hosting.md)) |
| Agents write Supabase-specific SQL or RLS policies in migrations | Integration & E2E suites run against plain Docker PostgreSQL (`db:migrate` fails immediately on non-standard SQL) |

* **Supervision & Guardrail Tax:** Medium — requires `check:arch` + port contract tests, both fully automated in CI.

## Pros and Cons of the Options

### Comparison at a Glance

| Criterion | Free-Tier Cloud Only behind Ports (Supabase PG + Supabase Storage + Resend) | 100% Self-Hosted Only (Docker PG + Local FS + Self-Hosted SMTP) | Standard PostgreSQL + Resend EmailPort + Dual Local/Supabase StoragePort via container.ts |
| :--- | :--- | :--- | :--- |
| `$0/month` Cost (D2) | High (cloud free tiers) | High (requires user VPS) | High (works on both `$0` cloud and self-hosted) |
| Self-Hosting Simplicity (D3) | Medium (requires 2 SaaS accounts) | Low-Medium (SMTP deliverability is hard) | High (`docker compose up` works out-of-the-box) |
| Offline Dev & E2E (D6) | Low (needs cloud storage mocks/creds) | High | High |
| Email Deliverability | High (Resend) | Low (self-hosted SMTP spam risk) | High (Resend in prod, stub in dev/E2E) |
| Effort to adopt | Low | Medium | Low-Medium |

### Free-Tier Cloud Only behind Ports (Supabase PG + Supabase Storage + Resend)

*   Good, because only one cloud adapter per port is maintained.
*   Bad, because local dev, Playwright E2E, and self-hosted Docker deployments require external Supabase Storage credentials or ad-hoc mocks.
*   Bad, because Supabase free-tier inactivity pausing can disrupt seasonal conferences.

### 100% Self-Hosted Only (Docker PG + Local FS + Self-Hosted SMTP)

*   Good, because zero external vendor accounts exist.
*   Bad, because self-hosting reliable SMTP (SPF/DKIM/DMARC/IP reputation) is notoriously difficult for non-profits and causes Magic Links to land in spam.
*   Bad, because local filesystem storage cannot run on stateless `$0` cloud hosts (Vercel/Render/Fly).

### Standard PostgreSQL + Resend EmailPort + Dual Local/Supabase StoragePort via container.ts

*   Good, because `DATABASE_URL` works identically across Docker PostgreSQL, Neon, and Supabase PG with zero proprietary lock-in.
*   Good, because `STORAGE_DRIVER=local` makes dev, E2E, and Docker self-hosting 100% offline and zero-config, while `STORAGE_DRIVER=supabase` supports stateless `$0` cloud deployments.
*   Good, because Resend behind `EmailPort` ensures Magic Links reach inboxes reliably at `$0/month`.
*   Bad, because two thin storage adapters must be kept in sync (mitigated by shared contract tests).

## Links

*   Refines [ADR-002-01: Supabase Amendment DDD Abstraction](002-01-use-supabase-amendment-ddd-abstraction.md)
*   Refines [ADR-005-01: Supabase Storage Amendment DDD Abstraction](005-01-use-supabase-storage-amendment-ddd-abstraction.md)
*   Confirms [ADR-011-01: Optional Email Abstraction](011-01-use-resend-email-amendment-optional-abstraction.md) and [ADR-017: Drizzle ORM with DDD Transactions](017-use-drizzle-orm-with-ddd-transactions.md)
*   Enforced by [ADR-026: Port Contract Tests and One-Command Self-Hosting](026-adopt-port-contract-tests-and-one-command-self-hosting.md)
*   Inception context: [Product Vision & Boundaries](../inception/1-product-vision-and-boundaries.md), [Trade-off Board](../inception/2-tradeoffs.md), [MVP Canvas](../inception/8-mvp-canvas-definition.md)
*   Workshop record: [Architecture Kickoff Canvas](_workshop/architecture-canvas.md)
*   External docs: [Drizzle ORM PostgreSQL](https://orm.drizzle.team/docs/get-started-postgresql), [Resend Docs](https://resend.com/docs)
