# Living Architecture

Project-agnostic `architecture.md` template for AI-assisted development. Give your AI tools (Claude Code, Gemini CLI, Cursor) full project context from the first second of every session.

## Why

AI tools start every session with zero context about your project's structure. They spend tokens re-discovering what exists, how it connects, and why it was built that way. Existing docs don't solve this:

- **README.md** is user-facing, not technical
- **CLAUDE.md / AGENTS.md** define rules, not architecture
- **ADRs** capture decisions, not current state
- **The code itself** is scattered across hundreds of files

`architecture.md` fills the gap: a single document describing what your project is, how it works, and why it was built that way. Updated as the code evolves.

## Prior Art

Living Architecture is not the first architecture documentation template, and it is not a replacement for the established ones.

[**arc42**](https://arc42.org) (Starke & Hruschka) is the closest relative: a 12-section, technology-neutral template for describing a system's architecture. It is written for people, stakeholders, architects, new team members, and stays deliberately abstract about implementation detail.

[**C4 model**](https://c4model.com) (Simon Brown) is a diagramming notation with four zoom levels, from system context down to code. It answers "draw me the shape of this system", not "what is in this repository right now".

[**4+1 view model**](https://en.wikipedia.org/wiki/4%2B1_architectural_view_model) (Kruchten, 1995) is the ancestor of both: architecture described through several concurrent views rather than one document.

The difference here is the assumed reader. This file is written to be loaded into an AI coding tool's context at the start of every session, which pushes it toward current implementation state rather than durable abstraction, and toward a single file that is cheap to read end to end.

| | arc42 | C4 | Living Architecture |
|---|---|---|---|
| Primary reader | people | people | AI coding tool |
| Form | 12-section template | 4-level diagram notation | 10 sections + 12 optional modules |
| Content bias | durable abstraction | structural shape | current implementation state |
| Scales by | author judgement | zoom level | L1/L2/L3 rule tied to file count |
| Typical output | wiki or multi-file doc | diagram set | one file |

Nine of arc42's twelve sections have a direct counterpart here. One is delegated rather than duplicated, and two are deliberately out of scope:

| arc42 section | Living Architecture |
|---|---|
| 1. Introduction and Goals | out of scope, belongs in README.md |
| 2. Constraints, 4. Solution Strategy | 8. Constraints & Trade-offs |
| 3. Context and Scope, 6. Runtime View | 3. Data Flow |
| 5. Building Block View | 2. Module Map |
| 7. Deployment View | 6. Configuration & Environment, Infrastructure Topology |
| 8. Crosscutting Concepts | 7. Security, i18n, Caching Strategy |
| 9. Architecture Decisions | referenced as ADRs, not duplicated |
| 10. Quality Requirements | not covered |
| 11. Risks and Technical Debt | 9. Known Tech Debt |
| 12. Glossary | Glossary (optional module) |

What this template prescribes that arc42 does not: pinned dependency versions, column-level data model, churn-based code hotspots, a depth rule tied to source file count, and optional modules with explicit trigger conditions. Those all follow from writing for a machine reader on a token budget.

If you already maintain arc42, do not maintain both by hand. Generate a condensed `architecture.md` from it and keep arc42 as the source of truth.

## Quick Start

1. Copy the template to your project:

```bash
curl -sL https://raw.githubusercontent.com/ceaksan/living-architecture/main/TEMPLATE.md -o architecture.md
```

2. Fill in each section. Use the [Depth Guide](DEPTH_GUIDE.md) to decide how much detail each section needs.

3. Reference it in your AI tool config:

```yaml
# .court.yml, CLAUDE.md, or equivalent
context_sources:
  - architecture.md
```

## Core Sections

Every project includes these 10 sections. Depth varies by project size.

| # | Section | What it captures |
|---|---------|-----------------|
| 1 | Stack & Dependencies | Packages, versions, which layer uses what |
| 2 | Module Map | Directory structure, file responsibilities |
| 3 | Data Flow | How data moves through the system |
| 4 | Route / API Structure | Endpoints, pages, middleware |
| 5 | Data Model | Tables, columns, relationships |
| 6 | Configuration & Environment | Env vars, secrets, deploy config |
| 7 | Security | Validation rules, auth flow, headers |
| 8 | Constraints & Trade-offs | Why the architecture is the way it is |
| 9 | Known Tech Debt | What needs fixing, prioritized |
| 10 | Code Hotspots | Most-changed, highest-risk files |

## Optional Modules

Include only what applies to your project. Delete the rest.

| Module | Include when |
|--------|-------------|
| Monorepo Structure | 2+ packages/workspaces |
| Background Jobs | Inngest, BullMQ, cron, queues |
| i18n | Multi-language content or UI |
| Membership / Access Control | Tier-based or role-based access |
| Webhook Processing | External service webhooks |
| Caching Strategy | KV, Redis, CDN, Cache API |
| Search | Pagefind, Algolia, Meilisearch |
| Content Collections | CMS, MDX, Astro collections |
| Design System | Defined visual language, tokens |
| Infrastructure Topology | Multi-service deployments |
| Dependency Graph | Complex internal dependencies |
| Glossary | Domain terms collide with generic terms, or modules reuse names |

## Depth Levels

Each section is written at one of three depths. Different sections in the same project can have different depths.

| Level | When | Example |
|-------|------|---------|
| **L1** | < 30 source files, simple projects | Flat tables, one-line descriptions, single diagrams |
| **L2** | 30-200 files, moderate complexity | Layer grouping, per-flow diagrams, column details |
| **L3** | > 200 files, complex systems | File-level detail, edge cases, metrics, query patterns |

See [DEPTH_GUIDE.md](DEPTH_GUIDE.md) for per-section examples at each level, with real project excerpts.

## Examples

| Example | Project Type | Files | Depth | Lines |
|---------|-------------|-------|-------|-------|
| [Small Static Site](examples/small-static-site.md) | Astro restaurant site, Cloudflare Pages | ~50 | L1 | ~180 |
| [Medium Membership](examples/medium-membership.md) | Next.js + Stripe + Neon, 3-tier courses | ~180 | L2 | ~450 |
| [Large Monorepo](examples/large-monorepo.md) | pnpm monorepo, NestJS + Kafka + BullMQ + AWS | ~1200 | L3 | ~500 (condensed) |

All examples are fictional but realistic, inspired by production patterns.

## Keeping It Current

`architecture.md` is only useful if it reflects the actual codebase. Three strategies:

1. **On change**: When you add a new dependency, route, or table, update the relevant section. Takes 2 minutes.

2. **PR check** (optional): A GitHub Action that maps changed files to architecture.md sections and posts an advisory comment on PRs. See `architecture-check.yml` (coming in v2).

3. **Daily review integration** (optional): Tools like [daily-code-review](https://github.com/ceaksan/daily-code-review) can use architecture.md as context input, creating a feedback loop where review findings feed back into Tech Debt and Hotspots sections.

## Related Projects

| Project | What it does |
|---------|-------------|
| [Decision Gate](https://github.com/ceaksan/decision-gate) | Multi-AI tribunal for evaluating specs and architectural decisions |
| [daily-code-review](https://github.com/ceaksan/daily-code-review) | Rotating code health audits with dual-LLM review |

## Background

Living Architecture was born from documenting 3 real projects of different sizes (50, 200, and 1000+ files). The structured approach saved significant time by giving AI tools immediate context instead of repeated codebase exploration.

Based on [Context Engineering Ekosistemi](https://ceaksan.com/tr/context-engineering-ekosistemi/) - a methodology for building persistent AI context layers for development workflows.

## License

MIT
