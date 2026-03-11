# Depth Guide

How deep to go for each section. Three levels: L1 (summary), L2 (detail), L3 (comprehensive).

## Depth Selection

### Default by Project Size

| Source Files | Default Depth |
|-------------|---------------|
| < 30 | L1 |
| 30-200 | L2 |
| > 200 | L3 |

Count source files only (exclude node_modules, .git, build output, tests).

### Per-Section Overrides

Overrides raise the default, never lower it.

| Condition | Section | Minimum |
|-----------|---------|---------|
| DB tables > 10 | Data Model | L2 |
| DB tables > 30 | Data Model | L3 |
| API endpoints > 20 | Route / API Structure | L2 |
| Env vars > 15 | Configuration | L2 |
| Background jobs > 5 | Background Jobs | L2 |
| Redirect rules > 50 | Route / API Structure | L3 |
| Components > 30 | Module Map | L2 |
| Workers/services > 3 | Infrastructure Topology | L2 |

---

## Section Examples

### Stack & Dependencies

**L1** (flat table):

```markdown
| Package | Version | Purpose |
|---------|---------|---------|
| astro | ^5.16.11 | Framework (static output) |
| @astrojs/cloudflare | ^12.6.12 | Cloudflare Pages adapter |
| @astrojs/sitemap | ^3.7.0 | XML sitemap + hreflang |
| tailwindcss | ^4.1.18 | CSS framework |
| @tailwindcss/vite | ^4.1.18 | Vite integration |
```

**L2** (layer grouping + location):

```markdown
### Runtime

| Package | Version | Purpose |
|---------|---------|---------|
| next | 15.3.0 | Framework (App Router, RSC) |
| next-auth | 5.0.0 | Auth (Google + credentials) |
| stripe + @stripe/stripe-js | 17.8.0 / 5.6.0 | Stripe server + client SDK |
| drizzle-orm | 0.39.0 | ORM (PostgreSQL) |
| zod | 3.24.0 | Validation |

### Infrastructure

| Layer | Technology | Detail |
|-------|-----------|--------|
| DB | PostgreSQL (Neon) | Frankfurt, pooled connection |
| Cache | Redis (Upstash) | Course metadata, progress, rate limiting |
| Hosting | Vercel | Auto-deploy on main push, ISR |

### Dev Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| drizzle-kit | 0.30.0 | Schema migrations |
| @biomejs/biome | 2.1.0 | Lint + format |
| vitest | 3.1.0 | Unit + integration tests |
```

**L3** (+ cross-package usage, version policy):

```markdown
### Runtime

| Layer | Technology | Version | Package |
|-------|-----------|---------|---------|
| Framework | Next.js (App Router) | ^15.1.0 | storefront, seller-dashboard |
| API | NestJS | ^11.0.0 | api |
| ORM | TypeORM | ^0.3.20 | api, shared/db |
| Jobs | BullMQ | ^5.34.0 | api, worker |
| Events | kafkajs | ^2.2.4 | api, worker |
| Search | @elastic/elasticsearch | ^8.17.0 | api, worker |
| State | Zustand | ^5.0.10 | storefront |

### Infrastructure

| Layer | Technology | Detail |
|-------|-----------|--------|
| Compute | AWS ECS Fargate | API (2 tasks), Worker (1 task) |
| DB | PostgreSQL 16 (AWS RDS) | eu-central-1, Multi-AZ |
| Cache | Redis 7.2 (ElastiCache) | Cluster mode, 3 shards |
| Events | Apache Kafka (MSK) | 3-broker, 12 topics |
| CDN / Storage | CloudFront + S3 | Product images, exports |

### Build & Tooling

| Tool | Version | Purpose |
|------|---------|---------|
| Turborepo | ^2.4.0 | Monorepo build orchestration |
| pnpm | 9.1.0 | Package manager (workspace) |
| tsup | ^8.4.0 | Library bundling (shared packages) |
| ESLint | ^9.18.0 | Flat config, shared across packages |

### Test

| Tool | Version | Purpose |
|------|---------|---------|
| Vitest | ^3.1.0 | Unit/integration tests |
| Supertest | ^7.1.0 | API endpoint tests |
| @testcontainers/postgresql | ^10.18.0 | Integration test DB |
```

---

### Module Map

**L1** (tree + one-liners):

```markdown
project/
├── src/
│   ├── components/   # Header, Footer, Menu, Gallery, Contact
│   ├── content/      # Blog posts, menu items (markdown)
│   ├── data/         # JSON: navigation, hours, locations
│   ├── layouts/      # BaseLayout (SEO, OG, JSON-LD)
│   ├── lib/          # i18n, seo, data loaders
│   ├── pages/        # /en/ and /es/ routes
│   └── styles/       # global.css (design tokens, typography)
├── docs/             # ADRs
└── public/           # Static assets, robots.txt
```

**L2** (+ purpose, counts, exports):

```markdown
### src/lib/

| File | Purpose |
|------|---------|
| db/schema.ts | Drizzle schema: 14 tables, relations, enums |
| db/queries.ts | Typed query helpers (courses, users, progress) |
| auth/config.ts | NextAuth providers, JWT callbacks |
| auth/guards.ts | requireAuth(), requireRole(), requireSubscription() |
| stripe/config.ts | STRIPE_PRICE_MAP, tier resolution, checkout |
| stripe/webhook.ts | Event routing, signature verification, DB sync |
| redis/cache.ts | getCachedCourse(), cacheProgress(), invalidateCache() |
| validations/course.ts | Zod: createCourseSchema, updateLessonSchema |

### src/components/ (52 total)

| Group | Count | Key Components |
|-------|-------|---------------|
| course/ | 9 | CourseCard, VideoPlayer, LessonList, Sidebar |
| student/ | 6 | ProgressBar, CertificateCard, Dashboard |
| instructor/ | 5 | CourseEditor, AnalyticsChart, RevenueCard |
| billing/ | 4 | PricingCards, CheckoutButton, PlanBadge |
| layout/ | 7 | Header, Footer, Sidebar, Breadcrumb, MobileNav |
| ui/ | 18 | Button, Dialog, Toast, Card, Input, etc. |
```

**L3** (+ file-level detail with sizes):

```markdown
### storefront (buyer-facing, Fargate)

| Layer | Detail |
|-------|--------|
| Pages | 48 routes: (shop) 18, (account) 8, (info) 6, search, api 8 |
| Components | 62 components: product/, cart/, checkout/, layout/, ui/ |
| Hooks | 9: useCart, useSearch, useWishlist, useFilters, ... |
| i18n | en.json (98KB), de.json (102KB), fr.json (101KB) |

**Internal package consumption:**

| Package | Imports | Usage |
|---------|---------|-------|
| @bazaar/ui | ~35 files | Button, Input, Modal, Table, Badge |
| @bazaar/types | ~20 files | DTOs, enums, API types |
| @bazaar/validators | ~12 files | Zod schemas (cart, checkout, review) |
```

---

### Data Flow

**L1** (single diagram):

```markdown
Request --> CDN Edge --> Static HTML (no server processing)
S3 --> Asset serving via CloudFront
Tally.so --> Form submissions (external)
```

**L2** (per-flow separation):

```markdown
### Auth Flow
Client --> NextAuth.js (Google OAuth or Credentials)
JWT session --> middleware --> route protection
Session --> API requests --> user lookup --> subscription check

### Payment Flow
Client --> Stripe Checkout Session --> hosted payment page
Stripe --> POST /api/webhooks/stripe --> signature verification
Event routing --> subscriptions table update --> tier recalculation

### Content Access
Request --> Session check --> Subscription query
Price ID --> STRIPE_PRICE_MAP --> Tier level --> requiredTier compare
Access granted --> Content / Denied --> Upgrade prompt
```

**L3** (+ edge cases, error paths):

```markdown
### Checkout Pipeline

POST /api/v1/orders (JWT required)
  |
  v
[Transaction] Validate cart --> InventoryService.reserveStock() (Redis DECR per SKU)
  |
  +-- Insufficient: 409, release all reservations
  +-- Success: OrderService.create() (status: PENDING)
  +-- PaymentService.createPaymentIntent() (transfer_group, application_fee)
  +-- Kafka: order.created
  |
  v
Client: stripe.confirmPayment(clientSecret)
  |-- success --> /orders/[orderId]/confirmation
  |-- failure --> retry or cancel
  |
  v
Stripe webhook (payment_intent.succeeded):
  1. SQS --> Worker --> OrderService.confirmPayment() --> status: PAID
  2. Per-seller Stripe Connect transfers (split by OrderItem)
  3. InventoryService.confirmReservation()
  4. Kafka: order.updated, payment.captured
  5. NotificationService: buyer email + seller notification

Failures:
  Payment failed --> PAYMENT_FAILED, stock released after 30min TTL
  Partial capture --> admin review queue
  Webhook replay --> stripe_event_id unique constraint (idempotent)
```

---

### Data Model

**L1** (table list):

```markdown
| Table | Purpose |
|-------|---------|
| users | User accounts |
| subscriptions | Active subscriptions |
| courses | Course catalog |
| lessons | Video lessons per course |
| webhook_events | Stripe webhook log |
```

**L2** (+ columns, relations):

```markdown
### users

| Column | Type | Note |
|--------|------|------|
| id | uuid | PK |
| email | text | unique |
| name | text | |
| stripe_customer_id | text | FK to Stripe |
| role | enum | student, instructor, admin |
| created_at | timestamptz | default now() |

Relations: 1->N subscriptions, 1->N enrollments, 1->N courses (as instructor)
```

**L3** (+ indexes, constraints, enums, migration notes):

```markdown
Source: packages/shared/db/entities/ (42 migrations). 28 models, 8 enums.

### Enums

| Enum | Values |
|------|--------|
| UserRole | BUYER, SELLER, ADMIN |
| OrderStatus | PENDING, PAID, PROCESSING, SHIPPED, DELIVERED, CANCELLED, REFUNDED |
| ProductStatus | DRAFT, ACTIVE, ARCHIVED, SUSPENDED |
| PayoutStatus | PENDING, PROCESSING, COMPLETED, FAILED, ON_HOLD |

### Order

| Column | Type | Constraint | Note |
|--------|------|-----------|------|
| id | uuid | @id | |
| buyerId | uuid | FK users.id | |
| status | OrderStatus | @default(PENDING) | |
| subtotal | Decimal(10,2) | | |
| total | Decimal(10,2) | | |
| stripePaymentIntentId | String | @unique | |
| paidAt | DateTime? | | Set on payment confirmation |
| createdAt | DateTime | @default(now()) | |

Relations: 1->N OrderItem, 1->N OrderStatusHistory
Index: @@index([buyerId, status]), @@index([stripePaymentIntentId])
```

---

### Known Tech Debt

**L1** (flat list):

```markdown
- No test framework (unit/e2e)
- No linter/formatter configured
- Catch-all route for legacy URLs
- External CDN dependency (no self-hosted fallback)
- Contact form relies on external service
```

**L2** (priority grouping):

```markdown
### High Priority
- Video hosting relies on external embed URLs. No upload pipeline or transcoding.
- Certificate PDF generation is synchronous. Will timeout on large batches.
- No email service integration. Notifications log to console.

### Medium Priority
- Course editor lacks autosave. Instructors can lose work on navigation.
- Search index rebuild is full reindex (no incremental). Slow at scale.
- Denormalized counters can drift. No reconciliation job.

### Low Priority
- No dark mode configured
- Admin panel minimal. Most admin tasks done via database directly.
- Test coverage below 40%.
```

**L3** (+ source references, impact analysis):

```markdown
### High Priority

| Item | Source | Impact | Related |
|------|--------|--------|---------|
| No circuit breaker on ES calls | Codebase audit #14 | Cluster failure cascades to API | ADR-pending |
| Payout calculation loads all orders to memory | Perf review #8 | OOM risk for large sellers | - |
| No distributed tracing | Observability review | Blind spots in Kafka pipeline | ADR-042 |

### Medium Priority

| Item | Source | Impact |
|------|--------|--------|
| order-processor.ts 18KB monolith | Codebase audit #22 | Hard to test, high coupling |
| Search reindex is full, not incremental | Perf review #3 | Slow at 500K+ products |

### KILLED (evaluated, not worth fixing)

| Item | Reason | Score |
|------|--------|-------|
| Replace TypeORM with Drizzle | Working fine, 42 migrations to redo | KILL 2.8/10 |
| Add GraphQL layer | REST sufficient, added complexity | KILL 3.1/10 |
```

---

## Optional Module Examples

### Background Jobs (L2)

```markdown
| Queue | Processor | Concurrency | Retry | Timeout |
|-------|-----------|-------------|-------|---------|
| orders | order-processor | 5 | 3x exponential | 30s |
| payments | payout-processor | 2 | 3x exponential | 60s |
| search-index | search-indexer | 3 | 5x exponential | 120s |
| notifications | notification-processor | 10 | 2x linear | 30s |
```

### i18n (L2)

```markdown
- Default locale: `en`
- Supported: `['en', 'de', 'fr']`
- URL-based: `/en/path` vs `/de/path` vs `/fr/path`
- Translation files: JSON per locale per app (6 files, 67-102KB each)
- Fallback: missing key --> English
- Sitemap: automatic hreflang links
```

### Caching Strategy (L2)

```markdown
| Layer | Technology | TTL | Invalidation |
|-------|-----------|-----|-------------|
| CDN | CloudFront | 1 year (hashed), 5min (images) | Versioned URLs |
| Application | Redis (ElastiCache) | varies | Kafka event-driven |
| Search | Elasticsearch | fresh on query | Bulk + incremental reindex |
| Inventory | Redis | 60s | Atomic update on stock change |
| Session | Redis | 7 days | Refresh token rotation |
| Browser | Cache-Control | varies | ETag + Last-Modified |

Target: 95%+ cache hit rate for catalog reads.
```
