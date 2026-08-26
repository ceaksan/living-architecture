# [Project Name] - Architecture

[One-line: what this project is and does.]

<!--
Living Architecture Template v1.1
Source: https://github.com/ceaksan/living-architecture
Depth: Set per section (L1/L2/L3)
Last verified: YYYY-MM-DD
-->

## Stack & Dependencies

<!--
L1: Flat table (package, version)
L2: Layer grouping (runtime, infra, build, test) + which package/workspace uses it
L3: + version policy, upgrade notes, bundle size impact, pinning rationale
-->

| Package | Version | Purpose |
|---------|---------|---------|
| | | |

### Infrastructure

| Layer | Technology | Detail |
|-------|-----------|--------|
| | | |

## Module Map

<!--
L1: Directory tree + one-line description per directory
L2: + purpose per directory, file count, main exports
L3: + file-level responsibility, line count, public interface/API surface
-->

```
project/
├── src/
│   ├── components/   #
│   ├── lib/          #
│   ├── pages/        #
│   └── ...
├── tests/
└── ...
```

## Data Flow

<!--
L1: Single ASCII diagram showing primary request → process → response path
L2: Separate diagrams per flow (auth, data, payment, etc.)
L3: + error paths, retry/fallback strategies, edge cases, timeout behavior
-->

```
Request → ... → Response
```

## Route / API Structure

<!--
L1: Flat list of routes/endpoints
L2: + static vs dynamic, auth requirements, HTTP methods
L3: + middleware chain, request/response format, rate limits, example payloads
-->

```
/path          # description
/path/:param   # description
```

## Data Model

<!--
L1: Table/collection list with one-line purpose each
L2: + column details, relationships, enum values, foreign keys
L3: + indexes, constraints, migration notes, common query patterns, row estimates
-->

| Table | Purpose |
|-------|---------|
| | |

## Configuration & Environment

<!--
L1: Env var list (name + purpose)
L2: + secret vs public, per-environment differences (dev/staging/prod)
L3: + KV/cache config, feature flag strategy, deployment pipeline config, CDN config
-->

| Variable | Purpose | Secret |
|----------|---------|--------|
| | | |

## Security

<!--
L1: Rule list (5-10 items)
L2: + validation patterns, auth flow diagram, header policy, CSP overview
L3: + threat model, attack surface analysis, CSP directive detail, rate limit strategy
-->

- [ ] ...

## Constraints & Trade-offs

<!--
L1: Table with decision, reason, trade-off columns
L2: + rejected alternatives and why
L3: + ADR references, decision context, revision history, re-evaluation triggers
-->

| Decision | Reason | Trade-off |
|----------|--------|-----------|
| | | |

## Known Tech Debt

<!--
L1: Flat list (10-15 items)
L2: + priority grouping (high/medium/low)
L3: + source references (audit, retro, ADR, TODO), impact analysis, related issues
-->

- ...

## Code Hotspots

<!--
L1: Top 5 most-changed files + change count
L2: + why they change often, associated risk
L3: + git-log metrics, cyclomatic complexity, ownership analysis
-->

| File | Changes | Risk |
|------|---------|------|
| | | |

---

## Optional Modules

<!--
Delete modules that don't apply to your project.
Each module follows the same L1/L2/L3 depth pattern.
-->

### Monorepo Structure

<!--
Include when: 2+ packages/workspaces (pnpm-workspace.yaml, lerna.json, nx.json, turbo.json)
L1: Package list with purposes
L2: + dependency graph, build order, shared packages
L3: + workspace config detail, cross-package imports, version strategy
-->

### Background Jobs

<!--
Include when: Inngest, BullMQ, cron jobs, task queues, workers
L1: Job list with trigger and purpose
L2: + input/output, retry strategy, timeout, schedule
L3: + concurrency limits, dead letter handling, monitoring, failure recovery
-->

### i18n

<!--
Include when: Multi-language content or UI
L1: Supported locales, default locale, URL strategy
L2: + translation pattern, fallback rules, content linking
L3: + translation workflow, coverage metrics, RTL support, date/number formatting
-->

### Membership / Access Control

<!--
Include when: Tier-based access, subscription gating, role-based permissions
L1: Tier table (name, price, access level)
L2: + access flow diagram, price ID mapping, fail-closed rules
L3: + subscription lifecycle (upgrade/downgrade/cancel), grace periods, webhook sync
-->

### Webhook Processing

<!--
Include when: External service webhooks (Paddle, Stripe, GitHub, etc.)
L1: Event list with handler description
L2: + event routing, idempotency strategy, signature verification
L3: + replay strategy, dead letter queue, webhook logging, retry behavior
-->

### Caching Strategy

<!--
Include when: KV, Redis, CDN, Cache API, in-memory cache
L1: Cache layer list with purpose
L2: + TTL per layer, invalidation triggers, hit rate targets
L3: + cache warming, stampede prevention, consistency model, monitoring
-->

### Search

<!--
Include when: Pagefind, Algolia, Meilisearch, Elasticsearch, custom search
L1: Search technology + index source
L2: + index pipeline, query flow, ranking strategy
L3: + facets, filters, relevance tuning, index size, rebuild strategy
-->

### Content Collections

<!--
Include when: CMS, MDX, Astro content collections, structured content files
L1: Collection list with content type
L2: + schema details, frontmatter fields, content organization pattern
L3: + validation rules, content lifecycle, migration notes, cross-references
-->

### Design System

<!--
Include when: UI-heavy project with defined visual language
L1: Font, color palette summary, key spacing values
L2: + typography scale, color system (CSS vars), button/component patterns
L3: + full component inventory, animation system, responsive breakpoints, accessibility
-->

### Infrastructure Topology

<!--
Include when: Multi-service/multi-worker/multi-region deployments
L1: Service list with hosting platform
L2: + deploy diagram, Worker/Function list, inter-service communication
L3: + scaling strategy, failover, DNS/CDN config, cost breakdown
-->

### Dependency Graph

<!--
Include when: Complex internal dependencies, shared libraries, potential circular imports
L1: Key dependency arrows (A depends on B)
L2: + import graph visualization, circular dependency check results
L3: + dependency inversion analysis, coupling metrics, refactoring candidates
-->

### Glossary

<!--
Include when: domain terms collide with generic programming terms, or 2+ modules use similar names
L1: Term table (term, meaning in this project)
L2: + where the term lives in code (module, table, type), terms it is confused with
L3: + renamed/deprecated terms and their replacements, naming differences between layers (DB vs API vs UI), term ownership
-->

| Term | Means here | Not to be confused with |
|------|-----------|-------------------------|
| | | |
