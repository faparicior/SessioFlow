# Architecture Decision Records (ADR)

This directory contains Architecture Decision Records (ADRs) for SessioFlow. Each ADR documents a significant architectural decision, providing context, alternatives considered, and consequences.

---

## Quick Reference

| Legend | LLM Corpus | Guardrail Tax |
| --- | --- | --- |
| 🟢 | High (>80%) | Low |
| ⚪ | — | Low-Med |
| 🟡 | Medium (30-80%) | Medium |
| 🟠 | Atypical (<30%, hallucination-prone) | Med-High |
| 🔴 | — | High |

| # | Decision | Status | Date | LLM Corpus | Guardrail Tax |
| --- | --- | --- | --- | --- | --- |
| [001](001-use-nextjs-as-frontend-framework.md) | Use Next.js as Frontend Framework | ✅ Approved | 2026-06-05 | 🟢 | 🟢 |
| [002-00](002-00-use-supabase-for-backend-and-database.md) | Use Supabase for Backend and Database | ⚠️ Superseded | 2026-06-05 | 🟡 | 🟡 |
| [002-01](002-01-use-supabase-amendment-ddd-abstraction.md) | **Amendment: DDD Abstraction Layer** | ✅ **Approved** | 2026-06-11 | 🟡 | 🟡 |
| [002-02](002-02-use-supabase-analysis-vendor-lock-in.md) | Vendor Lock-in Alternatives Analysis | ✅ **Accepted** | 2026-06-09 | 🟡 | 🟢 |
| [002-03](002-03-use-supabase-analysis-auth-strategy.md) | Authentication Strategy with DDD | ⚠️ Superseded (by 024) | 2026-06-11 | 🟡 | 🟡 |
| [002-04](002-04-use-supabase-impact-analysis.md) | Impact Analysis on Other ADRs | ✅ **Completed** | 2026-06-11 | 🟡 | ⚪ |
| [003](003-use-docker-compose-for-deployment.md) | Use Docker Compose for Deployment | ✅ Approved | 2026-06-05 | 🟢 | 🟢 |
| [004-00](004-00-implement-magic-link-authentication.md) | Implement Magic Link Authentication | ⚠️ Superseded | 2026-06-05 | 🟡 | 🟡 |
| [004-01](004-01-implement-magic-link-authentication-amendment-ddd-abstraction.md) | **Amendment: Auth with DDD Abstraction** | ✅ **Approved** | 2026-06-11 | 🟡 | 🟡 |
| [005-00](005-00-use-supabase-storage-for-files.md) | Use Supabase Storage for Files | ⚠️ Superseded | 2026-06-05 | 🟢 | ⚪ |
| [005-01](005-01-use-supabase-storage-amendment-ddd-abstraction.md) | **Amendment: Storage with DDD Abstraction** | ✅ **Approved** | 2026-06-11 | 🟡 | ⚪ |
| [006](006-use-restful-api-design.md) | Use RESTful API Design | ✅ Approved | 2026-06-05 | 🟢 | 🟢 |
| [007](007-use-zod-for-validation.md) | Use Zod for Validation | ✅ Approved | 2026-06-05 | 🟢 | 🟢 |
| [007-01](007-01-use-zod-validation-amendment-domain-purity.md) | **Amendment: Validation & Domain Purity** | ✅ **Approved** | 2026-07-18 | 🟠 | 🟡 |
| [008](008-implement-comprehensive-testing-strategy.md) | Implement Comprehensive Testing Strategy | ✅ Approved | 2026-06-05 | 🟢 | 🟢 |
| [009](009-adopt-domain-driven-design-structure.md) | Adopt Domain-Driven Design Structure | ✅ **Approved** | 2026-06-06 | 🟠 | 🔴 |
| [009-01](009-01-monorepo-backend-frontend-separation.md) | Monorepo with Backend/Frontend Separation | ❌ **Superseded** | 2026-06-25 | 🟢 | 🟢 |
| [010](010-use-tailwind-css-for-styling.md) | Use Tailwind CSS for Styling | ✅ Approved | 2026-06-05 | 🟢 | 🟢 |
| [011-00](011-00-use-resend-for-email-communications.md) | Use Resend for Email Communications | ⚠️ Superseded | 2026-06-05 | 🟢 | 🟡 |
| [011-01](011-01-use-resend-email-amendment-optional-abstraction.md) | **Amendment: Optional Email Abstraction** | ✅ **Approved (Optional)** | 2026-06-11 | 🟡 | ⚪ |
| [012](012-implement-ci-cd-with-github-actions.md) | Implement CI/CD with GitHub Actions | ✅ Approved | 2026-06-05 | 🟢 | 🟢 |
| [013](013-adopt-typescript-with-strict-mode.md) | Adopt TypeScript with Strict Mode | ✅ Approved | 2026-06-05 | 🟢 | 🟢 |
| [014](014-use-shadcn-ui-for-components.md) | Use shadcn-ui for Components | ✅ Approved | 2026-06-05 | 🟢 | 🟢 |
| [015](015-adopt-cqrs-pattern.md) | Adopt CQRS Pattern for Application Layer | ✅ **Approved** | 2026-06-29 | 🟡 | 🟠 |
| [016](016-dependency-injection-strategy-for-nextjs.md) | Dependency Injection Strategy for Next.js | ✅ Approved | 2026-07-01 | 🟠 | 🟡 |
| [016-01](016-01-controller-factory-di-amendment.md) | **Amendment: Controller Factory DI Pattern** | ✅ **Approved** | 2026-07-22 | 🟠 | 🟡 |
| [017](017-use-drizzle-orm-with-ddd-transactions.md) | Use Drizzle ORM with Transaction Support at Application Layer | ✅ Approved | 2026-07-01 | 🟡 | 🟡 |
| [018](018-implement-observability-for-debugging.md) | Implement Observability for AI-Assisted Debugging | ✅ Approved | 2026-07-04 | 🟡 | ⚪ |
| [019](019-use-ts-archunit-for-architecture-testing.md) | Use ts-archunit for Architecture Testing | ✅ Approved | 2026-07-10 | 🟠 | 🔴 |
| [020](020-use-api-schema-package-pattern-for-contract-definition.md) | Use API Schema Package Pattern for Contract Definition | ✅ **Accepted** | 2026-07-25 | 🟡 | 🟡 |
| [021](021-adopt-domain-module-structure-convention.md) | Adopt Domain Module Structure Convention | ✅ **Accepted** | 2026-07-25 | 🟠 | 🟡 |
| [022](022-accept-frontend-backend-type-decoupling-strategy.md) | Accept Frontend-Backend Type Decoupling Strategy | ✅ **Accepted** | 2026-07-25 | 🟡 | 🟡 |
| [023](023-comprehensive-monorepo-structure-update.md) | Comprehensive Monorepo Structure Update | ✅ **Accepted** | 2026-07-25 | 🟡 | 🟡 |
| [024](024-adopt-better-auth-with-ownership-authorization.md) | Adopt Better Auth Behind AuthPort with Ownership-Based Authorization | ✅ **Accepted** | 2026-11-29 | 🟡 | ⚪ |
| [025](025-adopt-standard-postgresql-and-dual-storage-adapters.md) | Adopt Standard PostgreSQL and Dual Local/Cloud Storage Adapters | ✅ **Accepted** | 2026-11-29 | 🟡 | 🟡 |
| [026](026-adopt-port-contract-tests-and-one-command-self-hosting.md) | Adopt Vitest Port Contract Tests and One-Command Self-Hosted Docker Compose | ✅ **Accepted** | 2026-11-29 | 🟢 | 🟢 |

---

## 🤖 AI & Agentic Ergonomics (AX)

Each ADR documents the **LLM friction** of its decision (see the `🤖 AI & Agentic Ergonomics` section in each file). The `LLM Corpus` and `Guardrail Tax` columns in the Quick Reference above are a generated view of its two enumerable fields: `LLM Corpus Alignment` (how common the pattern is in LLM training data) and `Guardrail Tax` (automated + human supervision overhead to keep agents on-plan). The legend table is printed directly above the Quick Reference table.

### 🔥 High-Friction Hot Spots (agent deviations concentrate here)

- **009 — DDD Structure** (Atypical / 🔴): corpus default is MVC/CRUD; Value Objects, layer isolation and pure handlers only survive via `check:arch` + ts-archunit.
- **019 — ts-archunit** (Atypical / 🔴): exotic tool → hallucinated APIs, vacuous rules, and guardrail-circumvention risk; arch tests are immutable for agents.
- **015 — CQRS** (Medium / 🟠): merged command/query handlers and missing DTOs are the typical relaxation; enforced by arch rules.
- **007-01 — Zod outside domain** (Atypical / 🟡): "validate inside the entity" is the corpus default; domain purity must stay machine-enforced.
- **016 / 016-01 — Factory-function DI & controller factories** (Atypical / 🟡): no corpus precedent; `container.ts` must be the only visible wiring path.

---

## ADR Categories

### 🔑 Core Technology Stack
- **001** - Frontend Framework: Next.js
- **002** - Backend/Database: Supabase
- **002-Amendment** - **Supabase with DDD Abstraction (Updated)**
- **007** - Validation: Zod
- **007-Amendment** - **Zod Validation with Domain Purity (Updated)**
- **009** - **Architecture: Domain-Driven Design**
- **010** - Styling: Tailwind CSS
- **013** - Type System: TypeScript Strict Mode

### 🔐 Authentication & Security
- **002a** - **Supabase Vendor Lock-in Analysis**
- **002b** - **Authentication Strategy with DDD Abstraction**
- **004** - Auth Method: Magic Links
- **004-Amendment** - **Auth with DDD Abstraction**
- **024** - **Better Auth Behind AuthPort with Ownership-Based Authorization**

### 💾 Data & Storage
- **005** - File Storage: Supabase Storage
- **005-Amendment** - **Storage with DDD Abstraction**
- **002a** - Database Alternatives Analysis
- **025** - **Standard PostgreSQL and Dual Local/Cloud Storage Adapters**

### 📧 Communication
- **011** - Email Service: Resend
- **011-Amendment** - **Optional Email Abstraction**

### 🔌 API Design
- **006** - API Architecture: RESTful Design

### 🏗️ Infrastructure & Deployment
- **003** - Containerization: Docker Compose
- **012** - CI/CD: GitHub Actions
- **023** - **Comprehensive Monorepo Structure Update (Supersedes 009-01)**

### 🧪 Development Practices
- **008** - Testing Strategy: Comprehensive Testing
- **009** - Code Organization: Domain-Driven Design
- **021** - **Domain Module Structure Convention**
- **022** - **Frontend-Backend Type Decoupling**
- **014** - UI Components: shadcn-ui

### 🔄 Application Architecture
- **015** - **CQRS Pattern for Application Layer**
- **016** - **Dependency Injection Strategy**
- **020** - **API Schema Package Pattern**

### 💾 Data Access & Persistence
- **017** - **ORM Selection: Drizzle with DDD Transactions**

### 🔍 Observability & Debugging
- **018** - **Observability for AI-Assisted Debugging**

### 🛡️ Development Practices & Quality
- **019** - **Architecture Testing: ts-archunit**
- **026** - **Vitest Port Contract Tests and One-Command Self-Hosted Docker Compose**

---

## Key Architectural Decisions

### 🔥 Authentication Strategy (Latest: ADR-024, superseding Auth0 recommendation in ADR-002-03 & ADR-004-01)

**Decision:** Adopt **Better Auth** (official `magicLink` plugin) over our own PostgreSQL + Drizzle database and `EmailPort`, isolated behind `AuthPort`, with explicit ownership-based authorization in `application/` and `domain/`.

**Key Benefits:**
- ✅ 100% `$0/month` self-hostable with zero external IdP account setup
- ✅ Native Drizzle ORM integration & framework-agnostic support for `apps/frontend` + `apps/backend`
- ✅ Offline local development and Playwright E2E testing via stub `EmailPort`
- ✅ Clean plugin upgrade path for OAuth (GitHub/Google), 2FA, or Passkeys in later waves

**See:** [ADR-024: Adopt Better Auth Behind AuthPort with Ownership-Based Authorization](024-adopt-better-auth-with-ownership-authorization.md)

---

### 🗄️ Database & Backend (Latest: ADR-025, refining ADR-002-01 + ADR-017)

**Decision:** Standard PostgreSQL via `DATABASE_URL` with Drizzle ORM and DDD repositories (zero Supabase-proprietary DB features or RLS lock-in)

**Updated Rationale:**
- ✅ 100% portable across Docker PostgreSQL (self-hosted) and any `$0` PostgreSQL free tier (Neon, Supabase PG, etc.) by changing only `DATABASE_URL`
- ✅ Drizzle ORM with Application-layer transactions (`ADR-017`) keeps `domain/` pure
- ✅ Integration & E2E suites run offline against vanilla Docker PostgreSQL

**Cost:** `$0/month` (self-hosted Docker PG or `$0` managed PostgreSQL free tiers)

---

### 📁 File Storage (Latest: ADR-025, refining ADR-005-01)

**Decision:** Dual `LocalFileStorageAdapter` (`STORAGE_DRIVER=local`) + `SupabaseStorageAdapter` (`STORAGE_DRIVER=supabase`) behind `StoragePort`, wired in `container.ts`

**Updated Rationale:**
- ✅ Zero-config offline dev, Playwright E2E, and Docker Compose self-hosting via `LocalFileStorageAdapter`
- ✅ Stateless `$0/month` cloud deployment via `SupabaseStorageAdapter` (1GB free tier)
- ✅ Shared Vitest `StoragePort` contract tests (`ADR-026`) prevent behavioral drift across adapters
- ✅ Easy future drop-in adapter for Cloudflare R2 / S3-compatible storage with zero domain changes

---

### 🏛️ Architecture Pattern (ADR-009 & ADR-023)

**Decision:** Domain-Driven Design (DDD) with Modular Monorepo Architecture

**Benefits:**
- ✅ Clear domain model with entities, value objects, aggregates
- ✅ Strict separation of concerns (Domain, Application, Infrastructure, Interfaces)
- ✅ Swappable infrastructure via repository pattern
- ✅ Shared peripheral contracts via `packages/api-definitions/`
- ✅ Decoupled frontend (`apps/frontend/`) and standalone microservice entrypoint (`apps/backend/`)
- ✅ Automated boundary enforcement via `ts-archunit` (ADR-019)

**Project Structure:**
```
sessioflow/
├── apps/
│   ├── frontend/               # Next.js web application (UI + API Route Handlers)
│   └── backend/                # Standalone API Gateway / Microservice entrypoint
│
├── packages/
│   ├── api-definitions/        # Data-only schemas & Zod validation (@sessioflow/api-definitions)
│   ├── modules/                # DDD Bounded Context Modules (@sessioflow/[module])
│   │   ├── conference/         # Conference bounded context
│   │   │   ├── domain/         # Entities, Value Objects, Domain Events & Interfaces
│   │   │   ├── application/    # CQRS Commands & Queries
│   │   │   ├── infrastructure/ # Drizzle ORM Repositories & Database mappings
│   │   │   ├── interfaces/     # HTTP Controller factories
│   │   │   └── container.ts    # Module Composition Root
│   │   └── [other-modules]/
│   └── shared/                 # Shared infrastructure
│       ├── database/           # Drizzle client (@sessioflow/shared-database)
│       └── logging/            # Structured Pino logger (@sessioflow/shared-logging)
```

---

## How to Use This Index

### Finding Decisions by Topic

**Technology Choices:**
- Look for ADRs in **Core Technology Stack** category
- Examples: Next.js, TypeScript, Tailwind CSS, Zod

**Architecture:**
- Look for ADRs in **DDD Structure** and **API Design**
- Examples: Domain-Driven Design, RESTful API

**Infrastructure:**
- Look for ADRs in **Infrastructure & Deployment**
- Examples: Docker Compose, GitHub Actions

**Authentication & Storage:**
- Look for ADRs in **Authentication & Security** and **Data & Storage**
- Examples: Auth0, NextAuth, Supabase Auth, DDD Abstraction

### Understanding ADR Status

| Status | Meaning |
|--------|---------|
| **Proposed** | Decision is under consideration |
| **Accepted** | Decision has been approved and implemented |
| **Under Discussion** | Decision is being actively debated |
| **Optional** | Decision is optional, can be deferred |
| **Deprecated** | Decision is no longer valid |
| **Superseded** | Decision has been replaced by a newer ADR |

---

## Related Documentation

### Command Documents & Skills
The ADR workflow is managed via four focused skills (the former `adr-manager` was split into these).
Their assets live alongside each skill:

| Task | Skill | Templates |
| :--- | :---- | :-------- |
| Create a new ADR | `/skill:adr-create` | [`TEMPLATE.md`](../../.agents/skills/sessioflow-sdlc/adr-create/templates/TEMPLATE.md) |
| Amend an existing ADR | `/skill:adr-amend` | [`TEMPLATE-AMENDMENT.md`](../../.agents/skills/sessioflow-sdlc/adr-amend/templates/TEMPLATE-AMENDMENT.md), [`TEMPLATE-ANALYSIS.md`](../../.agents/skills/sessioflow-sdlc/adr-amend/templates/TEMPLATE-ANALYSIS.md) |
| Validate quality & compliance | `/skill:adr-validate` | [`TEMPLATE-ADR_VALIDATOR.md`](../../.agents/skills/sessioflow-sdlc/adr-validate/templates/TEMPLATE-ADR_VALIDATOR.md) |
| Review alternatives & tech currency | `/skill:adr-review-alternatives` | [`TEMPLATE-ADR_ALTERNATIVES_ANALYSIS.md`](../../.agents/skills/sessioflow-sdlc/adr-review-alternatives/templates/TEMPLATE-ADR_ALTERNATIVES_ANALYSIS.md), [`TEMPLATE-EXECUTIVE_SUMMARY.md`](../../.agents/skills/sessioflow-sdlc/adr-review-alternatives/templates/TEMPLATE-EXECUTIVE_SUMMARY.md) |

> **No owner for `index` yet.** The old `adr-manager` `index` mode — rebuilding this catalog and the
> traceability matrix — has no successor skill after the split. Until one is assigned, maintain this
> README by hand and let `/skill:adr-validate` check that every record is listed here.

### Supporting Documents
- [ADR Structure Guide](STRUCTURE.md)
- [Analysis Reports](_reports/README.md)

---

## Creating & Managing ADRs

You manage ADRs by asking for the skill — skills run inside pi as `/skill:<name>`, there is no
`pi skill ... --mode` CLI:

1. **Draft a new ADR** — ask the AI, or run:
   ```text
   /skill:adr-create
   ```
2. **Review & validate** the draft (`docs/adr/0XX-your-decision.md`):
   ```text
   /skill:adr-validate
   ```
3. **Propose an amendment** to an active decision:
   ```text
   /skill:adr-amend
   ```
4. **Check the tech is still current** (alternatives analysis + executive summary):
   ```text
   /skill:adr-review-alternatives
   ```
5. **Link & index** — ⚠️ currently unowned. The split that replaced `adr-manager` deleted its
   `references/` guides (`6-update-adr-readme.md`, `4-generate-traceability-matrix.md`) and
   `TEMPLATE-TRACEABILITY_MATRIX.md` / `TEMPLATE-ADR_GENERATION_SUMMARY.md` with no successor skill.
   Until those are restored or reassigned, rebuild the index tables in this file by hand and let
   `/skill:adr-validate` verify each record is listed.

### ADR Template Structure

Each ADR follows this structure:
- **Title** - Short, imperative statement
- **Status** - Current state of the decision
- **Date** - When the decision was made
- **Decision Makers** - Who made the decision
- **Context** - Problem statement and constraints
- **Options** - Alternatives considered
- **Decision** - Chosen option and justification
- **Consequences** - Positive and negative outcomes
- **AI & Agentic Ergonomics (AX)** - LLM corpus alignment, expected agent biases, required guardrails, supervision/guardrail tax
- **Links** - Related documentation

---

## Statistics

| Metric | Count |
|--------|-------|
| **Total ADR Documents** | 36 (including amendments, analyses, and superseded decisions) |
| **AX Coverage** | 36 / 36 (LLM corpus alignment documented in every ADR) |
| **Corpus Distribution** | 🟢 High: 13 · 🟡 Medium: 17 · 🟠 Atypical: 6 |
| **Guardrail Tax Distribution** | 🟢 Low: 12 · ⚪ Low-Med: 6 · 🟡 Medium: 15 · 🟠 Med-High: 1 · 🔴 High: 2 |
| **Approved / Active** | 21 (including 1 Optional) |
| **Accepted** | 8 |
| **Completed Analyses** | 1 |
| **Superseded** | 6 |
| **Date Range** | 2026-06-05 to 2026-11-29 |
| **Architecture Pattern** | Modular Monorepo with DDD & CQRS (ADR-009, ADR-015, ADR-023) |

---

**Last Updated**: 2026-11-29
**Maintained By**: Technical Team
