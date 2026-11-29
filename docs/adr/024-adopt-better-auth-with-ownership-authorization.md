# Adopt Better Auth Behind AuthPort with Ownership-Based Authorization

* **Status:** Accepted
* **Date:** 2026-11-29
* **Decision Makers:** Fernando (Design Lead), AI Architecture Workshop
* **Supersedes:** [ADR-002-03](002-03-use-supabase-analysis-auth-strategy.md) (Auth0 MVP recommendation), [ADR-004-01](004-01-implement-magic-link-authentication-amendment-ddd-abstraction.md) (vendor recommendation)
* **Amended By:** N/A

## Summary

| | |
| :--- | :--- |
| **Decision** | Use Better Auth (with the official `magicLink` plugin) over our own PostgreSQL + Drizzle database and `EmailPort`, isolated behind `AuthPort`, paired with explicit ownership-based authorization in `application/` and `domain/`. |
| **Why** | Delivers 100% `$0/month` self-hostable authentication with zero external IdP account setup, native Drizzle integration, offline E2E testability, and framework-agnostic support for both `apps/frontend` and `apps/backend`. |
| **Scope** | Identity/Auth infrastructure adapter, HTTP controllers (`apps/frontend`, `apps/backend`), and `application/` + `domain/` authorization checks across all modules. |
| **Enforced by** | `check:arch`, `ts-archunit` (no `better-auth` imports in `domain/` or `application/`), and unit/contract tests. |
| **Main trade-off** | Auth tables and session lifecycle live in our PostgreSQL database instead of an externally managed IdP (Auth0), requiring us to keep `better-auth` updated. |

## Context and Problem Statement

Previous analysis ([ADR-002-03](002-03-use-supabase-analysis-auth-strategy.md) and [ADR-004-01](004-01-implement-magic-link-authentication-amendment-ddd-abstraction.md)) recommended Auth0 behind a DDD `AuthPort` for the MVP. During the Architecture Workshop, reviewing this choice against our confirmed drivers revealed a direct conflict: requiring every self-hosted non-profit deployment to create and configure an external Auth0 tenant undermines one-command self-hosting, introduces leaky OAuth/Universal Login abstractions across Next.js middleware, and forces artificial auth bypasses in Playwright E2E tests. Furthermore, Auth.js (NextAuth v5) has entered maintenance mode after its core team joined Better Auth.

For Wave 1 ("CfP Launcher"), users act as both Organizers (of their own conferences) and Speakers (of their own proposals), so authorization is resource-ownership-driven rather than global-role-driven.

**Decision Drivers:**
*   **`$0/month` Self-Hosting & Zero Mandatory External IdP:** Non-profits must be able to deploy SessioFlow with `docker compose up` without creating an Auth0 account.
*   **Modularity & Ports and Adapters:** Domain and application layers must remain completely decoupled from the authentication library.
*   **AI & Agentic Ergonomics (AX):** 1 developer supervises AI coding agents; auth must be strictly typed, offline-testable in E2E, and protected by automated architecture tests.
*   **Pragmatic Wave 1 Authorization (YAGNI):** Avoid premature RBAC/ABAC policy engines while keeping a clean evolution path for Wave 2 co-organizers and reviewers.

## Considered Options

*   Auth0 Free Tier behind AuthPort
*   Better Auth behind AuthPort with Ownership-Based Authorization
*   Custom DDD Magic Link Implementation

## Decision Outcome

**Chosen Option:** "Better Auth behind AuthPort with Ownership-Based Authorization"

**Justification:**
Better Auth is the active TypeScript-first standard for Next.js + Drizzle (the Auth.js core team merged into it). It provides native Drizzle schema generation, an official `magicLink({ sendMagicLink })` plugin that delegates email delivery directly to our existing `EmailPort`, and framework-agnostic server APIs that work identically across `apps/frontend` and `apps/backend`. Keeping auth data in our own PostgreSQL database eliminates external IdP lock-in and makes local dev and Playwright E2E tests 100% offline. Pairing this with explicit ownership checks in `application/` and `domain/` keeps Wave 1 authorization pure, simple, and unit-testable.

### Principles and Scope

| Aspect | Definition |
| :--- | :--- |
| Applies to | `packages/modules/*/src/**`, `apps/frontend/src/app/api/**`, `apps/backend/src/**` |
| Does not apply to | Public unauthenticated endpoints (e.g., `/api/health`, public CfP view) |
| Principle | Authentication resolves `Session -> ActorId` at the HTTP/interface boundary via `AuthPort`; authorization enforces resource ownership inside `application/` and `domain/` without external auth SDK dependencies. |
| Allowed exceptions | Next.js auth route handler (`/api/auth/[...all]/route.ts`) and `infrastructure/auth/` adapter may import `better-auth` directly. |

### Enforceable Rules

These rules are the source of the architecture tests. Every rule needs a verifier. A rule with no automated verifier must say `— manual review` and justify why.

| # | Rule | Applies to | Verified by | Failure signal |
| :---: | :--- | :--- | :--- | :--- |
| R1 | `domain/**` and `application/**` must never import `better-auth` or any external auth SDK | `packages/modules/*/src/{domain,application}/**` | `npm run check:arch` and `ts-archunit` layer isolation rules | CI / arch test fails |
| R2 | Better Auth `magicLink` delivery must invoke `EmailPort` rather than calling Resend/SMTP directly | `infrastructure/auth/**` | `AuthPort` contract test + unit test with stub `EmailPort` | Vitest contract suite fails |
| R3 | Protected Command/Query handlers must receive `actorId` and throw `ForbiddenError` on ownership violations | `packages/modules/*/src/application/**` | Vitest unit tests per handler | Unit test suite fails |
| R4 | Auth cookies must use `HttpOnly`, `SameSite=Lax`, and `Secure` in production | `infrastructure/auth/**` | — manual review (runtime cookie config inspected on auth setup PRs and verified via E2E) | PR review comment / E2E assertion |

### Consequences

*   **Positive:** 100% `$0/month` self-hostable with zero external IdP accounts; native Drizzle integration; offline Playwright E2E testing using stub `EmailPort`; official plugin path for future OAuth (GitHub/Google), 2FA, or Passkeys; pure unit-testable ownership authorization.
*   **Negative:** Auth tables (`user`, `session`, `account`, `verification`) are stored and migrated inside our PostgreSQL database; team is responsible for keeping `better-auth` patched for security updates.
*   **Risks:** See the table below.

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| AI agents call `auth.api.getSession()` directly inside `application/` or `domain/` | Breaks DDD isolation and couples use cases to Better Auth | Enforce R1 via `check:arch` and `ts-archunit`; expose only `AuthPort` in `container.ts` |
| Better Auth API changes across minor versions | Adapter compilation or runtime breakage | Pin minor versions, isolate all calls inside a single adapter file, and run `AuthPort` contract tests |
| Wave 2 requires co-organizers and reviewers beyond single owner | Ownership checks (`isOwnedBy`) become insufficient | Design domain methods around capability (`canBeManagedBy(actorId)`) backed by a future `conference_members` table |

### 🤖 AI & Agentic Ergonomics (AX)

* **LLM Corpus Alignment:** Medium (30-80%)

| Expected Agent Bias | Automated Guardrail |
| --- | --- |
| Agents import `better-auth` directly in route handlers or use cases instead of `AuthPort` | `ts-archunit` / `check:arch` import restriction on `domain/**` and `application/**` |
| Agents invent legacy NextAuth v4/v5 `getServerSession` syntax | TypeScript strict mode (`npm run typecheck`) + dedicated `infrastructure/auth/` adapter reference |
| Agents skip authorization checks in new Command/Query handlers | Mandatory handler unit tests covering unauthorized (`403`) cases + PR review checklist |

* **Supervision & Guardrail Tax:** Low-Medium — strict TypeScript API isolated inside `infrastructure/auth/`, backed by `check:arch` and `AuthPort` contract tests.

## Pros and Cons of the Options

### Comparison at a Glance

| Criterion | Auth0 Free Tier behind AuthPort | Better Auth behind AuthPort with Ownership-Based Authorization | Custom DDD Magic Link Implementation |
| :--- | :--- | :--- | :--- |
| `$0/month` Self-Hosting (D2/D3) | Low (requires external Auth0 tenant) | High (100% self-hosted on PG + Drizzle) | High (100% self-hosted) |
| Adapter Purity / No Leakage (D5) | Low-Medium (OAuth redirects & middleware leak) | High (clean `AuthPort` over own DB) | High (fully owned code) |
| Security Maturity (D7) | High (managed IdP) | High (audited library: CSRF, HttpOnly, token hashing) | Medium (high risk of subtle security bugs) |
| Offline Dev & E2E with AI (D6) | Low (requires tenant creds or bypass) | High (works offline with stub `EmailPort`) | High (works offline) |
| Effort to adopt | Medium | Low | High |

### Auth0 Free Tier behind AuthPort

*   Good, because enterprise-grade security, MFA, and brute-force protection are managed externally.
*   Good, because 25,000 MAU free tier costs `$0/month` for cloud deployments.
*   Bad, because every self-hosted non-profit must register an external Auth0 account and configure callback URLs.
*   Bad, because OAuth/Universal Login flows leak into frontend middleware and complicate offline E2E testing.

### Better Auth behind AuthPort with Ownership-Based Authorization

*   Good, because it is 100% self-hostable at `$0/month` using our existing PostgreSQL + Drizzle + `EmailPort`.
*   Good, because it is the active ecosystem standard (Auth.js core team merged into Better Auth) with native Drizzle support.
*   Good, because it is framework-agnostic and works cleanly across both `apps/frontend` and `apps/backend`.
*   Good, because official plugins allow adding OAuth, 2FA, or Passkeys later without rewriting auth.
*   Bad, because we manage auth schema migrations and library security updates in our own repository.

### Custom DDD Magic Link Implementation

*   Good, because it achieves 100% pure DDD code with zero third-party auth dependencies.
*   Bad, because rolling custom authentication with AI coding agents carries high risk of subtle security vulnerabilities (timing attacks, token reuse, session fixation, CSRF).
*   Bad, because adding OAuth or 2FA later requires significant manual implementation effort.

## Links

*   Supersedes [ADR-002-03: Authentication Strategy with DDD](002-03-use-supabase-analysis-auth-strategy.md)
*   Supersedes vendor choice in [ADR-004-01: Amendment Auth with DDD Abstraction](004-01-implement-magic-link-authentication-amendment-ddd-abstraction.md)
*   Related to [ADR-017: Drizzle ORM with DDD Transactions](017-use-drizzle-orm-with-ddd-transactions.md)
*   Related to [ADR-025: Standard PostgreSQL and Dual Storage Adapters](025-adopt-standard-postgresql-and-dual-storage-adapters.md)
*   Inception context: [Product Vision & Boundaries](../inception/1-product-vision-and-boundaries.md), [Trade-off Board](../inception/2-tradeoffs.md), [MVP Canvas](../inception/8-mvp-canvas-definition.md)
*   Workshop record: [Architecture Kickoff Canvas](_workshop/architecture-canvas.md)
*   External docs: [Better Auth Documentation](https://www.better-auth.com/docs)
