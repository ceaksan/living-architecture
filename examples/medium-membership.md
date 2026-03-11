# LearnHub - Architecture

Online course platform. Next.js 15 on Vercel with 3-tier subscription (Stripe), PostgreSQL, Redis caching, Algolia search, and bilingual UI (EN/TR).

<!--
Living Architecture Template v1.0
Source: https://github.com/ceaksan/living-architecture
Depth: L2 (all sections)
Last verified: 2026-03-12
Fictional example: ~180 source files, online course platform with subscriptions.
-->

## Stack & Dependencies

Source: package.json (last updated: 2026-03-12)
Private project | Node >=20 | pnpm 9.x | ESM module

### Runtime

| Package | Version | Purpose |
|---------|---------|---------|
| next | 15.3.0 | Framework (App Router, RSC, Server Actions) |
| react | 19.1.0 | UI library |
| next-auth | 5.0.0 | Auth (Google + credentials provider) |
| stripe + @stripe/stripe-js | 17.8.0 / 5.6.0 | Stripe server + client SDK |
| next-intl | 4.1.0 | i18n (EN/TR) |
| @upstash/redis + @upstash/qstash | 1.35.0 / 2.8.0 | Serverless Redis + job scheduling |
| algoliasearch | 5.20.0 | Search client |
| tailwindcss | 4.1.0 | CSS framework (Vite plugin) |
| zod | 3.24.0 | Input validation |
| drizzle-orm | 0.39.0 | ORM (PostgreSQL) |

### Infrastructure

| Layer | Technology | Detail |
|-------|-----------|--------|
| DB | PostgreSQL (Neon) | Frankfurt region, pooled connection |
| Cache | Redis (Upstash) | Course metadata, progress, rate limiting |
| Hosting | Vercel | Auto-deploy on main push, ISR |
| Auth | NextAuth.js v5 | Google OAuth + email/password |
| Payments | Stripe | Checkout Sessions, Customer Portal, webhooks |
| Search | Algolia | Course catalog index, instant search |
| Storage | Vercel Blob | Video thumbnails, instructor avatars |
| Jobs | Vercel Cron + QStash | Scheduled tasks, async processing |

### Dev Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| drizzle-kit | 0.30.0 | Schema migrations |
| @biomejs/biome | 2.1.0 | Lint + format |
| vitest | 3.1.0 | Unit + integration tests |
| @playwright/test | 1.50.0 | E2E tests |

## Module Map

```
learnhub/
├── src/
│   ├── app/
│   │   ├── [locale]/              # Locale-prefixed routes (EN/TR)
│   │   │   ├── (public)/          # (8) Landing, pricing, catalog, about, blog
│   │   │   ├── (auth)/            # (4) Sign-in, sign-up, forgot-password, verify
│   │   │   ├── (student)/         # (7) Dashboard, my-courses, progress, certificates
│   │   │   ├── (instructor)/      # (6) Course editor, analytics, revenue
│   │   │   └── (admin)/           # (3) Admin panel, users, reports
│   │   └── api/                   # Webhooks, auth, courses, progress, search, cron
│   ├── components/                # 52 total
│   │   ├── course/ (9)            # CourseCard, VideoPlayer, LessonList, Sidebar
│   │   ├── student/ (6)           # ProgressBar, CertificateCard, Dashboard
│   │   ├── instructor/ (5)        # CourseEditor, AnalyticsChart, RevenueCard
│   │   ├── billing/ (4)           # PricingCards, CheckoutButton, PlanBadge
│   │   ├── search/ (3)            # SearchBar, SearchResults, SearchFilters
│   │   ├── layout/ (7)            # Header, Footer, Sidebar, Breadcrumb
│   │   └── ui/ (18)               # Button, Dialog, Toast, Card, Input, etc.
│   ├── lib/                       # db/, auth/, stripe/, algolia/, redis/, qstash/, validations/
│   ├── hooks/ (8)                 # useProgress, useSubscription, useCourse
│   ├── i18n/                      # next-intl config + messages/{en,tr}.json
│   └── types/                     # TypeScript types (db, api, stripe)
├── drizzle/                       # 28 migration files
└── tests/                         # Vitest unit + Playwright E2E
```

### src/lib/ Key Files

| File | Purpose |
|------|---------|
| db/schema.ts | Drizzle schema: 14 tables, relations, enums |
| db/queries.ts | Typed query helpers (courses, users, progress, subscriptions) |
| auth/guards.ts | requireAuth(), requireRole(), requireSubscription() |
| stripe/config.ts | STRIPE_PRICE_MAP, tier resolution, checkout session creation |
| stripe/webhook.ts | Event routing, signature verification, DB sync |
| algolia/indexer.ts | Course indexing pipeline (title, description, tags, instructor) |
| redis/cache.ts | getCachedCourse(), cacheProgress(), invalidateCache() |
| qstash/jobs.ts | Job definitions: certificate generation, email, analytics |

## Data Flow

### Auth Flow

```
Client --> NextAuth.js (Google OAuth or Credentials)
Google: OAuth consent --> callback --> JWT session
Email: credentials --> bcrypt verify --> JWT session
JWT --> middleware --> route protection --> subscription check
```

### Payment Flow

```
Client --> /api/courses/checkout --> Stripe Checkout Session
Stripe hosted page --> payment --> success/cancel URL redirect
Stripe --> POST /api/webhooks/stripe --> signature verification
Verified event --> webhook_events (idempotency) --> stripe/webhook.ts
  checkout.session.completed --> create subscription record
  customer.subscription.updated --> update tier
  customer.subscription.deleted --> downgrade to Free
  invoice.payment_failed --> flag account, queue email via QStash
```

### Course Access

```
Request --> middleware --> session check --> subscription query
Subscription --> STRIPE_PRICE_MAP --> tier level (free/pro/team)
Tier >= course.requiredTier --> lesson served
Tier < course.requiredTier --> upgrade prompt
No subscription --> Free tier (preview lessons only)
```

### Search Flow

```
Course publish --> Server Action --> DB insert --> QStash job
QStash --> /api/search/reindex --> Algolia saveObjects()
Student --> SearchBar --> Algolia instant search (client-side)
```

## Route / API Structure

### Pages (28 routes + 5 ISR)

```
ISR:  /[locale]/                 Homepage (60s)
      /[locale]/courses          Catalog (60s)
      /[locale]/pricing          Tiers
      /[locale]/about            About
      /[locale]/blog/[slug]      Posts (300s)

Auth: /[locale]/courses/[slug]/lessons/[id]   Required, Pro+
      /[locale]/dashboard                      Required
      /[locale]/my-courses                     Required
      /[locale]/certificates                   Required, Pro+
      /[locale]/instructor/*                   Instructor role
      /[locale]/admin                          Admin role
```

### API (9 endpoints)

| Method | Path | Auth |
|--------|------|------|
| POST | /api/webhooks/stripe | Stripe signature |
| GET/POST | /api/auth/[...nextauth] | Public |
| POST | /api/courses/checkout | Session |
| POST | /api/courses/[id]/enroll | Session |
| GET/PATCH | /api/progress/[courseId] | Session |
| POST | /api/search/reindex | QStash signature |
| POST | /api/cron/{certificate-check,analytics-rollup,trial-expiry} | Vercel Cron |

## Data Model

14 tables, 28 Drizzle migrations. Source: `lib/db/schema.ts`.

### users

| Column | Type | Note |
|--------|------|------|
| id | uuid | PK |
| email | text | unique |
| name | text | |
| password_hash | text | nullable (OAuth users) |
| role | enum | student, instructor, admin |
| stripe_customer_id | text | FK to Stripe |

Relations: 1-->N subscriptions, 1-->N enrollments, 1-->N courses (instructor)

### subscriptions

| Column | Type | Note |
|--------|------|------|
| user_id | uuid | FK users.id |
| stripe_subscription_id | text | unique |
| status | enum | active, trialing, canceled, past_due |
| tier | enum | free, pro, team |
| price_id | text | Maps to tier via STRIPE_PRICE_MAP |
| current_period_end | timestamptz | Access valid until |

### courses

| Column | Type | Note |
|--------|------|------|
| instructor_id | uuid | FK users.id |
| title_en / title_tr | text | Bilingual |
| slug | text | unique |
| category | enum | development, design, business, marketing |
| difficulty | enum | beginner, intermediate, advanced |
| required_tier | enum | free, pro, team |
| thumbnail_url | text | Vercel Blob |
| lesson_count | integer | Denormalized |

Relations: 1-->N lessons, 1-->N enrollments, 1-->N reviews

### lessons

| Column | Type | Note |
|--------|------|------|
| course_id | uuid | FK courses.id |
| title_en / title_tr | text | Bilingual |
| video_url | text | External embed URL |
| sort_order | integer | Sequence |
| is_preview | boolean | Free access without subscription |

### Supporting Tables

| Table | Purpose |
|-------|---------|
| enrollments | user + course enrollment records |
| progress | Per-lesson completion tracking |
| certificates | Completion certificates with PDF URL |
| reviews | Course ratings (1-5) and comments |
| webhook_events | Stripe webhook idempotency (unique stripe_event_id) |
| daily_analytics | Aggregated views, enrollments, completions per day |

## Configuration & Environment

| Variable | Secret | Note |
|----------|--------|------|
| DATABASE_URL | Yes | Neon pooled connection |
| NEXTAUTH_SECRET / NEXTAUTH_URL | Yes / No | JWT signing + callback URL |
| GOOGLE_CLIENT_ID / SECRET | No / Yes | Google OAuth provider |
| STRIPE_SECRET_KEY / WEBHOOK_SECRET | Yes | Server key + webhook verification |
| NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY | No | Client-side Stripe |
| UPSTASH_REDIS_REST_URL / TOKEN | No / Yes | Redis connection |
| QSTASH_TOKEN / SIGNING_KEY | Yes | Job auth + verification |
| ALGOLIA_APP_ID / ADMIN_KEY | No / Yes | Server indexing |
| NEXT_PUBLIC_ALGOLIA_SEARCH_KEY | No | Client search |
| BLOB_READ_WRITE_TOKEN | Yes | Vercel Blob storage |

Validated at build via `@t3-oss/env-nextjs`. Dev: `.env.local`, prod: Vercel env vars.

## Security

- Zod validation on all user input before DB operations
- Unknown/expired subscription defaults to Free (fail-closed)
- Video URLs never expose direct storage paths
- Stripe webhook + QStash signatures verified on every request
- Server Actions use requireAuth(), never trust client role
- Rate limiting via Upstash Redis sliding window
- Passwords: bcrypt, cost 12

Auth chain: NextAuth middleware --> JWT --> requireAuth() (401) --> requireRole() (403) --> requireSubscription() (pricing redirect).

Headers: nosniff, DENY, HSTS 63072000s, strict-origin-when-cross-origin, CSP for Stripe/Google/Algolia/Blob.

## Constraints & Trade-offs

| Decision | Trade-off | Rejected |
|----------|-----------|----------|
| Next.js 15 App Router | RSC complexity | Remix, SvelteKit |
| Stripe | Higher fees, more config | LemonSqueezy, Gumroad |
| Neon PostgreSQL | Vendor lock-in | PlanetScale, Railway |
| Upstash Redis | Latency vs dedicated | Railway Redis |
| Algolia | Cost at scale | Meilisearch, Typesense |
| Vercel Blob | Small files only | S3, R2 |
| QStash | Limited job features | BullMQ, Trigger.dev |
| Drizzle ORM | Smaller ecosystem | Prisma, Kysely |

## Known Tech Debt

### High Priority

- Video hosting relies on external embed URLs. No upload pipeline or transcoding.
- Certificate PDF generation is synchronous in cron. Timeout risk on large batches.
- No email service. Trial expiry notifications log to console only.

### Medium Priority

- Course editor lacks autosave. Work can be lost on navigation.
- Algolia full reindex only (no incremental). Slow past 500 courses.
- Denormalized lesson_count can drift. No reconciliation job.
- Search filters English-only. Turkish names not indexed.

### Low Priority

- No dark mode (Tailwind dark variant not configured).
- Admin panel minimal. Most tasks done via direct DB access.
- Test coverage below 40%.

## Code Hotspots

| File | Why It Changes | Risk |
|------|---------------|------|
| lib/stripe/config.ts | Tiers, prices, promos | Billing source of truth |
| lib/stripe/webhook.ts | New events, sync logic | Tier misassignment risk |
| lib/db/schema.ts | Schema evolution | Migration errors |
| components/course/VideoPlayer.tsx | Provider changes | Core UX impact |
| app/[locale]/(student)/dashboard | Feature iteration | Primary student page |

---

## Optional Modules

### Membership / Access Control

| Level | Name | Monthly | Yearly | Access |
|-------|------|---------|--------|--------|
| 0 | Free | $0 | $0 | Preview lessons, catalog browsing |
| 1 | Pro | $19.99 | $179.99 | All courses, progress, certificates |
| 2 | Team | $49.99 | $449.99 | Pro + team management, shared progress |

3 Stripe Products, 6 Price IDs (monthly + yearly per paid tier). Free tier has no Stripe record. Source of truth: `lib/stripe/config.ts` STRIPE_PRICE_MAP.

```
1. NextAuth session check (JWT)
2. users --> stripe_customer_id --> subscriptions (active | trialing)
3. Price ID --> STRIPE_PRICE_MAP --> tier level (0-2)
4. tier >= course.required_tier --> render / else --> pricing redirect
```

No subscription or expired: level 0. Fail-closed.

### Webhook Processing

```
Stripe --> POST /api/webhooks/stripe
  1. stripe.webhooks.constructEvent (signature verify)
  2. Log to webhook_events (stripe_event_id = idempotency key)
  3. Duplicate? return 200
  4. Route: checkout.session.completed --> create subscription
         customer.subscription.updated --> update tier
         customer.subscription.deleted --> set free
         invoice.payment_failed --> flag + queue notification
  5. Drizzle transactions for all DB writes
```

### Caching Strategy

| Layer | Technology | TTL | Invalidation |
|-------|-----------|-----|-------------|
| ISR pages | Vercel Edge | 60-300s | revalidatePath() |
| Course metadata | Upstash Redis | 10min | Server Action |
| Student progress | Upstash Redis | 5min | API call |
| Search | Algolia CDN | N/A | QStash reindex |
| Thumbnails | Vercel Blob CDN | 1 year | New upload |
| Session | NextAuth JWT | 30 days | Token rotation |

Key prefix: `lh:course:{id}`, `lh:progress:{userId}:{courseId}`. SWR pattern for course metadata.

### Search

Technology: Algolia. Index: `learnhub_courses` (title, description, category, difficulty, instructor, tags). Pipeline: course publish --> QStash --> `/api/search/reindex` --> `saveObjects()`. Client: `react-instantsearch`. Facets: category, difficulty, required_tier, language. Ranking: relevance > enrollments > rating > recency. Env-separated indices (dev/prod prefix).

### i18n

Default: `en`. Supported: `['en', 'tr']`. Library: next-intl 4.x (App Router). URL: prefix-based (`/en/courses`, `/tr/kurslar`). Files: `messages/en.json` (62KB), `messages/tr.json` (68KB). DB content in separate columns (title_en, title_tr). Detection: Accept-Language, cookie fallback. Sitemap: automatic hreflang.

### Background Jobs

| Job | Trigger | Retry | Timeout |
|-----|---------|-------|---------|
| certificate-check | Cron daily 02:00 | 2x | 60s |
| analytics-rollup | Cron daily 03:00 | 2x | 120s |
| trial-expiry | Cron daily 08:00 | 2x | 30s |
| reindex-course | QStash on publish | 3x exp | 30s |
| send-welcome-email | QStash on checkout | 3x exp | 15s |
| send-payment-failed | QStash on fail | 3x exp | 15s |

Cron in `vercel.json`. QStash from webhook handler + Server Actions. All endpoints verify signatures.
