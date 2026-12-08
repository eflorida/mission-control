# Full-Stack Architecture Reference

**An agentic-first backbone for TypeScript web applications**

| | |
|---|---|
| Status | v1.0 — Living document |
| Last updated | 2026-08-13 |
| Audience | Staff/senior engineers starting a green-field project; tech leads adapting an existing one |
| Scope | General-purpose backbone. Specific applications adjust at the defined seams (§2) and decision points (§8) — never by forking the spine. |

---

## How to read this document

Part I gives the principles — read these even if you skim everything else, because every concrete choice below is derived from them. Part II defines the architecture: seams, stack, layout, and patterns. Part III covers quality: testing and the agentic-first development practices. Part IV is reference material: decision tables, short-form ADRs for the contentious calls, and a day-one bootstrap checklist.

A note on what this document is *not*: it is not a framework tutorial and it does not pin exact package versions. It pins **decisions and their triggers**. Versions move; the seams don't.

---

# Part I — Principles

These eight principles generate every recommendation in this document. When you face a decision this document doesn't cover, derive the answer from these rather than inventing a new rule.

## P1. The backbone is a set of seams, not a list of packages

The durable part of this architecture is four contracts (§2). Everything else — the framework, the ORM, the queue, the auth provider — is a swappable implementation behind one of them. Applications customize at the seams (a rendering profile, a queue implementation, a backend tier, a Postgres extension); the seams themselves do not move. This is what makes the model general: it absorbs use-case-specific optimization without structural change.

## P2. Forward-looking, not bleeding edge

Adopt the *current stable default* of mature ecosystems, and let the bleeding edge only ever touch an implementation *behind* a seam — never the seam itself. That way you can adopt late and swap safely. Concretely: React Server Components are stable and adopted fully; the newest caching directives are adopted conservatively and explicitly (§5.5).

## P3. Verification over understanding

Human-era architecture optimized for a reader with small working memory and persistent learning. AI agents invert that: enormous working memory, zero persistence between sessions. The design goal shifts from "can a person understand this?" to "can a machine verify this?" Types, schemas, pure functions, and enforced boundaries were always good ideas; agents raise the interest rate on them.

## P4. Guardrails over guidance

Anything that must be true gets enforced by a machine check — compiler, lint rule, dependency-boundary rule, test, hook — not written in prose. Agents (and humans) reliably comply with what is enforced and eventually violate what is merely documented. Prose is reserved for what *cannot* be checked: intent, rationale, trade-offs.

## P5. The codebase is the prompt

Agents pattern-match aggressively to existing code. Every file is a few-shot example teaching the next contributor how this repo does things. Consequences: one blessed way to do each thing; a marked golden-path reference implementation (§7.4); inconsistency treated as a defect because it compounds.

## P6. Feedback loops are the senses

An agent is exactly as good as its ability to know it's wrong. Fast typecheck, strict lints, fast unit tests, and structured logs are the perception system of the development process. CI wall-clock time is a first-class performance budget: slow CI throttles a fleet, not a team.

## P7. No more tools than necessary

Every dependency carries three costs: maintenance, context (agents must load and reason about it), and — new in the agentic era — an **agent tax** on unpopular technology, because models are measurably more reliable in high-training-density stacks. Boring, popular technology is now *objectively* better, not just conservatively safer. Add a tool only when a defined trigger fires (§8).

## P8. State the escalation trigger, not just the default

Every default in this document ships with the explicit condition under which you outgrow it. "We'll know when we need it" is not a trigger. This keeps the minimal stack honest (you are not under-engineering — the upgrade path is written down) and prevents over-engineering (you may not add the tool before its trigger fires).

---

# Part II — Architecture

## §2. The four seams

The spine of the architecture is four contracts. Each has a rule for what may cross it, and each is enforced mechanically (P4) via dependency-boundary lint rules (§7.3).

### Seam 1 — The schema seam (`packages/contracts`)

Zod schemas defining every data shape that crosses a process or trust boundary: API payloads, view models, form inputs, queue job payloads, environment variables.

**Rules**
- Schemas are **pure**: no framework imports — no React, no Prisma, no Next, no Fastify. This is what lets them outlive every other choice in this document.
- TypeScript types are always **inferred** (`z.infer`), never hand-written in parallel. One source of truth.
- External data is parsed **once**, at the boundary where it enters. Internal calls between already-validated layers do not re-parse.
- DRY is **non-negotiable at this seam** (contrast §7.2): a shape defined twice is a bug.

**Extension paths**: generate OpenAPI for external consumers; generate JSON Schema for agent/MCP tool definitions; drive form validation (react-hook-form resolver); seed test fixtures. The same schema serves validation, types, docs, and machine-readable specification.

### Seam 2 — The component seam (pure renderers)

Presentational components are **pure functions of their props**: no data fetching, no global state, no side effects. Internal UI state (an open/closed toggle, a hover) is permitted; anything shared is not.

**Rules**
- Renderers live in `packages/ui` (shared) or feature folders (local) and may import only: React, styling, other renderers, and types from `contracts`.
- Orchestrator components own coordination: server-state hooks, shared client state, composition of renderers. Keep them thin — the heavy lifting lives in custom hooks (`useInvoices()`), not inline in the orchestrator body.
- Renderers are tested with zero mocks. If a renderer needs a mock, it isn't a renderer.

**Extension paths**: renderers port cleanly into a future design-system package, Storybook, or a React Native app.

### Seam 3 — The data seam (server data-access layer)

All reads and writes go through plain functions in a server-only DAL (`apps/web/src/server/dal/` or `packages/dal`) that **accept domain inputs and return view models validated against `contracts`**.

**Rules**
- Callers never know whether data came from Prisma, an external API, or a cache. Swapping sources happens behind this line.
- No ORM types escape the DAL. The return type is always a contracts view model.
- Plain exported functions — no repository-pattern class hierarchies, no DI containers. Explicit beats clever (§7.2).

### Seam 4 — The work seam (queue interface)

Anything that outlives a request goes through a thin, owned interface: `enqueue(job)` / `defineHandler(job)`. The default implementation is pg-boss on Postgres; upgrading to BullMQ or a durable-execution engine is an implementation swap behind this interface, not a refactor.

**Rules**
- No web-process `setTimeout`/fire-and-forget for real work. If it matters, it's a job.
- Job payloads are contracts schemas (Seam 1), so jobs are replayable and inspectable.

---

## §3. Technology stack

Selection criteria, in order: fitness for the seam model → maturity and training-data density (P7) → operational simplicity → exit path.

| Layer | Choice | Why | Exit / upgrade path |
|---|---|---|---|
| Language | TypeScript, max strictness (`strict`, `noUncheckedIndexedAccess`, exhaustive switches) | The primary verification surface (P3) | — |
| Framework | Next.js App Router, RSC-first | Mature default; server-side data layer collapses BFF hops | Codemods per major; seam discipline keeps upgrades mechanical |
| Schemas | Zod | De facto standard; richest ecosystem (form resolvers, OpenAPI, type providers) | Schemas are pure → portable to any consumer |
| Server state (client) | RSC props by default; TanStack Query where interactive | Query only where client interactivity demands it (§5.2) | TanStack is framework-agnostic |
| Client state | URL params → React Context → (Zustand on trigger) | §5.3 | Zustand is a drop-in escalation |
| Styling | Tailwind CSS v4 + owned headless components (shadcn-style) | Highest agent reliability; you own the component code — no library hostage on upgrades | Design tokens as CSS variables → theming/white-label |
| Database | PostgreSQL | Specializes internally before you ever need a second store: `jsonb`, pgvector, PostGIS, RLS, full-text, `SKIP LOCKED` | Second store only on proven mismatch (§8) |
| ORM | Prisma | Schema file is excellent agent context; TypeScript-native engine; mature migrations | Drizzle is the SQL-first alternative — pick one org-wide, stop relitigating |
| Queue | pg-boss (behind Seam 4) | Real queue semantics, zero new infrastructure | → BullMQ/Redis (volume) → Inngest/Temporal (durable multi-step) |
| Standalone API | Fastify (only when triggered, §5.4) | Fast, schema-first via `fastify-type-provider-zod` — same contracts | — |
| Auth | Better Auth | Data in **your** Postgres; plugin system (orgs, SSO, 2FA, API keys); standard OIDC; no per-MAU pricing | Owned data = migration to anything is possible; Clerk is the managed alternative (ADR-3) |
| Monorepo | pnpm workspaces + Turborepo | Boring, fast, well-documented; additive growth | Nx if you someday need its generators/graph — unlikely |
| Unit/component tests | Vitest + Testing Library | One runner everywhere | — |
| Network mocking | MSW | Mocks at the fetch layer, not the module layer | — |
| DB integration tests | Testcontainers (real Postgres) | Mocked-DB tests are how ORM bugs ship | — |
| E2E | Playwright (+ Stagehand selectively) | §6.3 | — |
| Deployment | Container-deployable by default (standalone output) | Keeps the backbone portable | Vercel per-app for DX; containers for control |

**Version policy**: track the current stable major of each; adopt new majors within one quarter of release using official codemods; never adopt pre-release APIs in the spine (P2).

---

## §4. Repository layout

```
repo/
├── AGENTS.md                  # Root agent context (≤1 page): commands, rules, golden-path pointer
├── apps/
│   ├── web/                   # Next.js app (App Router)
│   │   ├── AGENTS.md          # App-specific context
│   │   └── src/
│   │       ├── app/           # Routes (file-system routing — additive, conflict-free)
│   │       ├── features/      # Feature folders: orchestrators, hooks, local renderers
│   │       └── server/dal/    # Data-access layer (Seam 3)
│   ├── worker/                # pg-boss consumer — added at Tier 2 (§5.4)
│   └── api/                   # Fastify — added at Tier 3 (§5.4)
├── packages/
│   ├── contracts/             # Zod schemas + inferred types (Seam 1) — the spine
│   ├── db/                    # Prisma schema, client, migrations
│   ├── ui/                    # Shared pure renderers (Seam 2)
│   ├── queue/                 # Work-seam interface + pg-boss impl (Seam 4)
│   └── config/                # Shared tsconfig, eslint (incl. boundary rules)
├── docs/
│   ├── architecture.md        # This document (or a copy adapted to the project)
│   ├── adr/                   # Decision records — the "why" agents can read (§7.5)
│   └── plans/                 # Durable multi-session work plans (§7.6)
├── .claude/skills/            # Repo-shipped agent skills: procedures as code (§7.4)
└── turbo.json / pnpm-workspace.yaml
```

**Layout rules**
- Adding a feature means **adding files, not editing shared ones**. No barrel `index.ts` files; no central registries that every feature must touch. This minimizes merge-conflict surface for parallel agents and humans alike.
- Every package gets an `AGENTS.md` when its conventions diverge from the root's. Keep each under a page; link, don't inline.
- New apps and packages are purely additive — the monorepo is what makes the backend tiers (§5.4) cheap to add later, which is what makes it safe to start minimal.

---

## §5. Application patterns

### §5.1 Data flow: RSC-first

The default read path has no client-side fetching at all:

```
Postgres → Prisma → DAL function (parse/transform → view model) → Server Component → renderer props
```

- **Server Components fetch; renderers render.** Pages and layouts call DAL functions directly. Data arrives at renderers as validated, render-ready view models — no client-side loading state for first paint.
- **Mutations** go through Server Actions (single consumer) that call DAL write functions, validating input with contracts schemas.
- **Route handlers exist for exactly two things**: webhooks/callbacks from external systems, and endpoints consumed by TanStack Query on the client (§5.2).
- Streaming with `<Suspense>` is the default answer to slow queries — not client fetching.

### §5.2 Server state on the client: earn the query

TanStack Query is permitted only where server state is *interactive on the client*: polling/live updates, infinite scroll, optimistic mutations, complex refetch orchestration. Each usage names its reason. Everything else arrives as RSC props.

Wrap queries in feature hooks (`useInvoices()`), never inline `useQuery` in components — the hook is the reusable, testable unit, and it keeps orchestrators thin.

### §5.3 Client state hierarchy

In strict order; each level requires the previous one to be insufficient:

1. **URL (search params)** — the default home for any state that describes *what the user is looking at*: filters, tabs, selections, date ranges, pagination. Typed via `nuqs`. This is deliberately promoted to the top of the hierarchy: URL state gives shareable/reproducible views, survives refresh, works with the back button — and makes every view **addressable by an agent with a single tool call**, no DOM automation needed. Design views so their full display state round-trips through the URL.
2. **React Context** — low-frequency shared state that shouldn't be in the URL: session, theme, feature flags. Because TanStack Query absorbs server-state management, Context's re-render weaknesses rarely bite — most apps never leave this level.
3. **Zustand** — added only on a *measured* re-render problem or genuinely high-frequency shared client state (canvas editors, real-time cursors). Not before.

### §5.4 Backend tiers

Three tiers. Each is **additive** — adding a tier never rewrites a previous one. Do not add a tier before its trigger fires (P8).

| Tier | What | Trigger |
|---|---|---|
| **1 — BFF only** (start here) | Next.js server side is the entire backend: DAL + Server Actions + minimal route handlers | Default for a single web consumer |
| **2 — `apps/worker`** | Plain Node process consuming the queue (Seam 4). Not an HTTP framework — just handlers | The **first** piece of work that outlives a request: emails, syncs, exports, LLM pipelines, scheduled jobs |
| **3 — `apps/api` (Fastify)** | Standalone schema-first API using the same contracts | Any of: a second consumer (mobile/partner/CLI); websockets or long-lived connections; API scaling independently of rendering; a team-boundary or deploy-cadence split |

Rationale for the tier split: Next.js's server side is a rendering runtime, not a service platform — it has no sanctioned place for work that outlives a request, regardless of hosting model. But "we have background jobs" justifies a worker, not an HTTP framework. Keeping those triggers separate is what prevents both under- and over-engineering.

**Hosting note**: serverless is a deployment choice, not a Next.js property. Self-hosted Next is a persistent Node process (long-lived DB pools fine). On serverless platforms, use connection pooling (pgbouncer or equivalent) and respect function timeouts — or deploy containers.

### §5.5 Rendering & caching posture

- **Dynamic by default.** No ambient/implicit caching anywhere.
- **Caching is always explicit and per-surface** (Cache Components / `'use cache'`, tag-based revalidation), adopted conservatively (P2).
- Each application picks a profile at the surface level: content/marketing surfaces lean into static generation and cache components; app/dashboard surfaces stay dynamic. Because caching is explicit rather than ambient, the profile is an adjustment, not a re-architecture.

---

# Part III — Quality

## §6. Testing strategy

### §6.1 The matrix

| Level | Tool | Target | Mocking policy |
|---|---|---|---|
| Static | `tsc --noEmit` + strict ESLint (incl. boundary rules) | Everything, every PR | — |
| Unit | Vitest | Contracts transforms, DAL logic, hooks, utilities | Mock nothing you own |
| Component | Vitest + Testing Library | Renderers (zero mocks — that's the point of Seam 2); orchestrators sparingly | MSW at the network boundary only |
| Integration | Vitest + Testcontainers | DAL against **real Postgres**; worker handlers end-to-end | Never mock the ORM |
| Contract | Shared schemas + typecheck (free); explicit contract tests only when an external team consumes the API | Cross-service shapes | — |
| E2E | Playwright | Critical user flows only — thin layer | — |

### §6.2 Test-integrity checks (agent-era additions)

Agents introduce a new failure mode: tests that overfit, asserting whatever the code currently does rather than what it *should* do. Countermeasures:

- **Humans own acceptance criteria.** Behavioral criteria are written (or approved) by a human before implementation; agents implement against them. Tests trace to criteria.
- **Mutation testing** (Stryker) on the core — `contracts` and DAL — run nightly/weekly, not per-PR. It tests the tests.
- **Property-based tests** (fast-check) for parsing/transform logic. Formerly too expensive to hand-write; now cheap, since agents write the generators.

### §6.3 E2E: Playwright first, AI selectively

- Write Playwright resiliently by default: `getByRole` and accessible-name selectors (which survive most refactors with zero AI), `data-testid` only where semantics don't exist.
- Add **Stagehand** `act()` steps only for flows with high UI churn. Its action caching resolves a selector via LLM once, replays deterministically, and re-invokes the model only on failure — bounded cost, no per-run nondeterminism. Do not write whole suites in natural language.
- CI: typecheck + unit + component on every PR; integration on every PR (Testcontainers is fast enough); full E2E on merge to main, tagged smoke subset on PR.

## §7. Agentic-first development practices

Agents write most of the code; humans specify and judge. These practices assume that division and make it safe.

### §7.1 Practices promoted (do more than human-era norms)

- **Maximum strictness everywhere** — every increment of compiler/lint strictness is an increment of agent self-correction, at near-zero cost.
- **One blessed way per task** (P5). Competing patterns in the repo are defects: the next generation copies one at random.
- **"Why" comments and ADRs as infrastructure.** Agents have no tribal knowledge; they will confidently "simplify" deliberate weirdness unless the rationale is adjacent to the code. Comments explain *why*; ADRs explain decisions; the *what* is the code's job.
- **Docs maintained like code.** A drifted doc is worse than no doc — agents trust it uncritically. Context docs are updated in the same PR that invalidates them; doc drift is a review blocker.
- **Environment determinism.** Clone → `pnpm install` → `pnpm test` goes green with no tribal steps: committed `.env.example`, seeded fixtures, Testcontainers, lockfile discipline. A remote agent that can't onboard in two minutes caps your parallelism.

### §7.2 Practices demoted (human-era habits to retire)

- **DRY absolutism.** Repetition used to cost human keystrokes; abstraction saved them. Agents type for free, and every indirection layer costs context and accuracy. New posture: **DRY at the seams, WET at the edges** — two similar orchestrators are fine; the clever generic abstraction is not.
- **Implicit magic.** Convention-over-configuration, decorator DI, "name the file right and it works" — agents can't grep for magic. Explicit imports and plain functions win. (This is also why the DAL is plain functions, not a repository-class hierarchy.)
- **Cleverness.** Optimize for legibility per token, not keystrokes saved.
- **Scaffolding CLIs / boilerplate generators.** Replaced by the golden path (§7.4) — agents generate from examples better than templates do. (Deterministic codegen *from schemas* stays.)
- **Conflict-prone conventions.** Barrel files, central registries, giant shared manifests — hot files bottleneck parallel agents. Additive file layouts win (§4).

### §7.3 Guardrails (enforce, don't document)

Mechanical enforcement for every architectural rule in this document:

- **Boundary lint** (ESLint `no-restricted-imports` or dependency-cruiser): renderers can't import Prisma/DAL; `contracts` can't import React/Prisma/Next; nothing outside `packages/db` imports Prisma client types; nothing outside `packages/queue` imports pg-boss.
- **Hooks on agent actions** (pre/post-edit, not just pre-commit): auto-run typecheck after edits; block schema changes in `contracts` without a changeset; require human approval for destructive operations (migrations against shared environments, data deletion, dependency additions).
- **CI as the outer wall**: everything above plus tests, with a hard wall-clock budget (P6). Target: PR feedback < 10 minutes.
- **Dependency additions are a reviewed decision** (P7), not a side effect of an agent solving a task.

### §7.4 Repo-shipped agent context

- **`AGENTS.md` hierarchy** — root file (≤1 page): the commands, the hard rules, a pointer to the golden path and this document. Per-package files only where conventions diverge. Every edit reviewed like code.
- **The golden path** — one exemplary, complete feature slice (schema → migration → DAL → page/action → orchestrator → renderer → tests), explicitly marked as the reference implementation. Agents copy it; reviewers judge deviations from it. This is the single highest-leverage artifact in the repo — keep it pristine.
- **Skills** (`.claude/skills/` or equivalent) — recurring procedures as executable checklists: "add an API resource," "add a migration," "release." The paved path as code, not as a wiki page.

### §7.5 Decision records

Short-form ADRs in `docs/adr/`, one per consequential decision: context, decision, trigger to revisit. Ten lines is fine. The audience is *both* the next engineer and every future agent session — this is the tribal knowledge agents don't have. Part IV of this document seeds the initial set.

### §7.6 Plans as artifacts

Multi-session work lives in `docs/plans/<slug>.md`: goal, approach, done/remaining, open questions. Ephemeral workers (agents, and honestly humans too) require durable state; chat history is not durable state. A task interrupted at 80% must be resumable by a different agent tomorrow.

### §7.7 The human role

Humans concentrate at the two ends of the loop:

- **Specification**: acceptance criteria, schema/contract design, ADRs, the golden path.
- **Judgment**: reviewing intent and architecture — does this change do the right thing, at the right seam, for reasons consistent with the ADRs? Lints, types, and tests review the code itself.

Review economics shift accordingly: smaller PRs, more of them; commit messages carry reasoning (machine-parseable, conventional-commit style); provenance noted when useful.

---

# Part IV — Reference

## §8. Decision points (quick reference)

Consult this table before adding anything. If the trigger hasn't fired, don't add it (P8).

| Decision | Default | Add / change when |
|---|---|---|
| Client-side fetching | RSC props | Polling, infinite scroll, optimistic updates, live data → TanStack Query for that feature |
| Client state store | URL → Context | Measured re-render problem or high-frequency shared client state → Zustand |
| Background work | None | First job that outlives a request → `apps/worker` + pg-boss |
| Queue engine | pg-boss | Sustained volume beyond Postgres comfort → BullMQ/Redis; durable multi-step workflows with human gates → Inngest/Temporal |
| Standalone API | None | Second consumer, websockets, independent API scaling, or team split → Fastify `apps/api` |
| API contract format | Shared zod package | External team consumes the API → generate OpenAPI from the same schemas |
| Second data store | Postgres (+ extensions) | A proven workload mismatch that a Postgres extension cannot cover — measured, not feared |
| Auth | Better Auth | Auth is not a differentiator AND you need enterprise B2B features (SSO/SCIM admin UX) faster than you can assemble them → Clerk (accept lock-in + per-MAU cost consciously) |
| Caching | Dynamic, explicit opt-in | Content-heavy surface with measurable win → static generation / cache components for that surface |
| E2E authoring | Plain Playwright | UI churn breaking selectors despite role-based queries → Stagehand `act()` for those flows |
| Search | Postgres full-text | Relevance-ranked search at scale → dedicated engine (e.g. Typesense/Meilisearch) behind the DAL seam |
| New dependency (any) | Don't | A named trigger in this table, or an ADR justifying the agent tax (P7) |

## §9. Architecture decision records (seed set)

Copy these into `docs/adr/` and evolve them there.

### ADR-1: RSC-first data flow
**Context**: Two viable React data models — client-fetching (SPA-style, react-query everywhere) vs server-first (RSC). Mixing them ad hoc per developer/agent rots App Router codebases.
**Decision**: RSC-first. Client-side queries are the exception and must name their trigger (§5.2).
**Revisit if**: the app becomes predominantly real-time/interactive (dashboard-of-live-widgets shaped), at which point the query layer grows and this inverts.

### ADR-2: PostgreSQL-first, one store
**Context**: Document DBs offer schema flexibility; Postgres offers `jsonb`, pgvector, RLS, full-text, queue semantics — most NoSQL use cases, transactionally.
**Decision**: Postgres is the only store until a workload mismatch is *measured*. Specialize inside Postgres (extensions) before adding a second store.
**Revisit if**: a specific access pattern demonstrably outgrows it (e.g. sustained high-write event streams → consider a log store *for that workload only*).

### ADR-3: Better Auth over managed auth (Clerk)
**Context**: Clerk has best-in-class DX and prebuilt B2B UI, but user data lives in their cloud, lock-in is deep, and per-MAU pricing scales against you. Better Auth stores users in your Postgres, is plugin-extensible (orgs, SSO, 2FA, API keys), speaks standard OIDC, and preserves every exit path.
**Decision**: Better Auth. Data ownership and reversibility outweigh assembly convenience for a backbone.
**Revisit if**: a specific application needs enterprise SSO/SCIM admin UX on a deadline that assembly can't meet — Clerk is the sanctioned alternative for that app, decided consciously.

### ADR-4: Three-tier backend with explicit triggers
**Context**: "Next.js can't do backend" and "always add a real API service" are both wrong. Next's server side handles request-scoped work well and background work not at all; a worker ≠ an HTTP framework.
**Decision**: Tier 1 BFF-only → Tier 2 worker (first out-of-request job) → Tier 3 Fastify (second consumer / websockets / independent scaling / team split). Tiers are additive.
**Revisit if**: never — this *is* the revisit mechanism.

### ADR-5: Prisma over Drizzle
**Context**: Both mature. Drizzle is SQL-first and lighter; Prisma's schema file is a single high-value context artifact for agents, migrations are batteries-included, and the TypeScript-native engine removed its historical weight.
**Decision**: Prisma, org-wide, to end per-project relitigating. (An org whose team thinks in SQL may standardize on Drizzle instead — the requirement is *one* answer, behind the DAL seam.)
**Revisit if**: query-shape control becomes a recurring performance ceiling.

### ADR-6: Tailwind + owned headless components
**Context**: Utility CSS has the highest agent reliability (styling colocated with markup = complete context in one file); shadcn-style vendoring means no component-library dependency to upgrade around.
**Decision**: Tailwind v4, design tokens as CSS variables, components vendored into `packages/ui`.
**Revisit if**: a design-system team ships tokens/components as its own product — fold into that pipeline.

### ADR-7: Monorepo (pnpm + Turborepo)
**Context**: Agents (especially remote/cloud agents) need whole-system context: contracts, docs, plans, and all consumers in one clone. Polyrepo splits the context an agent needs across fetch boundaries.
**Decision**: Single monorepo; additive apps/packages; shared `contracts` as the spine; `AGENTS.md` hierarchy for scoped context.
**Revisit if**: org scale forces ownership boundaries that CODEOWNERS within one repo cannot express.

## §10. Green-field bootstrap checklist

Day one, in order:

1. **Scaffold the monorepo**: pnpm workspace + Turborepo; `apps/web` (Next.js, App Router, TypeScript strict); `packages/{contracts,db,ui,config}`.
2. **Turn every guardrail on before writing features**: max TS strictness, ESLint with boundary rules (§7.3), Prettier, typecheck+lint+test in CI with a wall-clock budget. Retrofitting strictness is 10× the cost.
3. **Stand up verification**: Vitest + Testing Library; MSW; Testcontainers wired to `packages/db`; Playwright with one smoke test. `pnpm test` green from a cold clone.
4. **Wire the spine**: first contracts schema → Prisma model + migration → DAL function → Server Component page → renderer. Env validation via a zod-validated typed env module. Better Auth with the Prisma adapter.
5. **Build the golden path**: make that first feature slice exemplary — this is the artifact every future contributor (human or agent) copies. Include its tests. Mark it in `AGENTS.md`.
6. **Write the context layer**: root `AGENTS.md` (commands, hard rules, golden-path pointer); `docs/adr/` seeded from §9; empty `docs/plans/`; this document at `docs/architecture.md`.
7. **Add agent hooks**: post-edit typecheck; approval gates on migrations, deletions, and dependency additions.
8. **Ship the walking skeleton**: deploy the container (or Vercel project) with CI/CD before feature work begins. Deployment problems found on day 2 are cheap; on day 60, expensive.

Do **not** add on day one: Fastify, a worker, Redis, Zustand, Storybook, feature flags, or any tool whose trigger (§8) hasn't fired.

---

## Glossary

| Term | Meaning |
|---|---|
| **Seam** | A stable contract behind which implementations swap without structural change (§2) |
| **View model** | A render-ready, schema-validated shape produced by the DAL — what components consume |
| **Renderer** | A pure presentational component: props in, JSX out, no shared state or effects |
| **Orchestrator** | A component that composes renderers and coordinates state/hooks; owns no presentation detail |
| **Golden path** | The marked reference feature slice that all new work imitates (§7.4) |
| **Guardrail** | A machine-enforced rule (lint, hook, CI check), as opposed to guidance (prose) |
| **Agent tax** | The reliability penalty AI agents pay in low-training-density (niche) technology |
| **Tier** | One of the three additive backend stages: BFF → worker → standalone API (§5.4) |

---

*Maintenance: this document is code (§7.1). Changes go through PR review; the ADR set grows as decisions are made; the "Last updated" date moves with every substantive change. If practice and document disagree for more than one sprint, one of them is wrong — fix whichever it is.*


