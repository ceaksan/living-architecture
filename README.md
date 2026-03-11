# Living Architecture

Project-agnostic `architecture.md` template for AI-assisted development. Give your AI tools (Claude Code, Gemini CLI, Cursor) full project context from the first second of every session.

## Why

AI tools start every session with zero context about your project's structure. They spend tokens re-discovering what exists, how it connects, and why it was built that way. Existing docs don't solve this:

- **README.md** is user-facing, not technical
- **CLAUDE.md / AGENTS.md** define rules, not architecture
- **ADRs** capture decisions, not current state
- **The code itself** is scattered across hundreds of files

`architecture.md` fills the gap: a single document describing what your project is, how it works, and why it was built that way. Updated as the code evolves.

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
