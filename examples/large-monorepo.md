# Bazaar - Architecture

pnpm monorepo (Turborepo). Multi-vendor e-commerce marketplace: storefront, seller dashboard, API server, event streaming, 25+ background jobs, 28 DB models.

<!--
Living Architecture Template v1.0
Source: https://github.com/ceaksan/living-architecture
Depth: L3 (all sections)
Last verified: 2026-03-12
Condensed example: 5 sections at full L3 depth, remaining sections abbreviated.
Fictional project: ~1200 files, 10 packages, 25+ background jobs, 28 DB models.
-->

## Stack & Dependencies

Project v2.8.0 | Node >=20 | pnpm 9.1.0 | Caret ranges, lock committed. Major upgrades require ADR.

### Runtime

| Package | Version | Workspace | Pin Rationale |
|---------|---------|-----------|---------------|
| Next.js (App Router) | ^15.1.0 | storefront, seller-dashboard | RSC for catalog pages |
| React | ^19.0.0 | storefront, seller-dashboard | Server Components, Actions |
| NestJS | ^11.0.0 | api | Modular backend, DI container |
| TypeORM | ^0.3.20 | api, shared/db | Active Record + Data Mapper, migration-based |
| BullMQ | ^5.34.0 | api, worker | Redis-backed job queues |
| @nestjs/microservices | ^11.0.0 | api | Kafka consumer/producer |
| kafkajs | ^2.2.4 | api, worker | Event streaming |
| @elastic/elasticsearch | ^8.17.0 | api, worker | Product search + autocomplete |
| next-intl | ^4.7.0 | storefront, seller-dashboard | App Router i18n (en/de/fr) |
| nestjs-i18n | ^11.0.0 | api | API error messages, validation |
| @stripe/stripe-js | ^5.5.0 | storefront, seller-dashboard | Client-side Stripe Connect |
| stripe | ^17.7.0 | api | Server-side Stripe Connect (split payments) |
| ioredis | ^5.4.2 | api, worker | BullMQ transport + app cache |
| Zustand | ^5.0.10 | storefront | Cart state (2.1KB gzip) |
| zod | ^3.24.0 | api, storefront, seller-dashboard | Shared validation schemas |

### Build & Tooling

| Tool | Version | Purpose |
|------|---------|---------|
| Turborepo | ^2.4.0 | Monorepo build orchestration |
| pnpm | 9.1.0 | Package manager (workspace) |
| TypeScript | ^5.7.0 | Strict mode, project references |
| ESLint | ^9.18.0 | Flat config, shared across packages |
| Prettier | ^3.5.0 | Code formatting |
| tsup | ^8.4.0 | Library bundling (shared packages) |

### Test

| Tool | Version | Purpose |
|------|---------|---------|
| Vitest | ^3.1.0 | Unit/integration tests |
| @playwright/test | ^1.50.0 | E2E tests (storefront flows) |
| Supertest | ^7.1.0 | API endpoint tests |
| @testcontainers/postgresql | ^10.18.0 | Integration test DB |

### Infrastructure

| Layer | Technology | Detail |
|-------|-----------|--------|
| Compute | AWS ECS Fargate | API (2 tasks), Worker (1 task), 2 Next.js apps |
| DB | PostgreSQL 16 (AWS RDS) | eu-central-1, Multi-AZ, 28 tables |
| Cache | Redis 7.2 (ElastiCache) | eu-central-1, cluster mode, 3 shards |
| Search | Elasticsearch 8.15 (EC2) | 3-node cluster, 6 indices |
| Events | Apache Kafka (MSK) | 3-broker, 12 topics, 3-day retention |
| Storage | AWS S3 | Product images, seller docs, exports |
| CDN | CloudFront | Static assets + image transforms |
| Queue | SQS | Webhook ingestion, email delivery |
| DNS | Route 53 | bazaar.example.com |

## Module Map

```
bazaar/
  apps/
    storefront/                              # Next.js 15, buyer-facing — 48 pages + 8 API routes
      src/app/[locale]/
        (shop)/                              # 18 routes (home, catalog, product/[slug], cart, checkout)
        (account)/account/                   # 8 routes (orders, reviews, wishlist, settings, addresses)
        (info)/                              # 6 routes (about, contact, help, terms, privacy, sellers)
        search/                              # Search results + filters
      src/app/api/                           # 8 routes (cart, checkout, webhooks/stripe, reviews)
      src/components/                        # 62 components: product/, cart/, checkout/, layout/, ui/
      src/hooks/                             # 9 hooks (useCart, useSearch, useWishlist, useFilters)
      src/i18n/                              # en.json (98KB), de.json (102KB), fr.json (101KB)

    seller-dashboard/                        # Next.js 15, seller-facing — 32 pages + 6 API routes
      src/app/[locale]/(dashboard)/dashboard/
        products/ (5), orders/ (4), analytics/ (3), payouts/ (2), settings/ (4)
      src/app/[locale]/(auth)/               # 3 routes (login, register, forgot-password)
      src/components/                        # 41 components: product-form/, charts/, tables/, layout/
      src/lib/actions/                       # 14 server action modules (largest: products 28KB)
      src/i18n/                              # en.json (67KB), de.json (71KB), fr.json (69KB)

    api/                                     # NestJS 11, REST API — 84 endpoints, 14 modules
      src/
        modules/                             # auth, users, products, categories, orders, payments,
                                             # inventory, reviews, search, notifications, sellers,
                                             # shipping, admin, webhooks
        common/                              # guards/ (Jwt, Roles, Seller, Admin), interceptors/,
                                             # filters/ (HttpException, TypeORM), pipes/
        config/                              # DB, Redis, Kafka, S3, Stripe, ES config
        migrations/                          # 42 TypeORM migrations

    worker/                                  # BullMQ + Kafka consumer — 25+ job processors
      src/
        processors/                          # 10 BullMQ processors
          order-processor.ts (18KB), inventory-processor.ts (12KB),
          search-indexer.ts (14KB), notification-processor.ts (11KB),
          payout-processor.ts (16KB), image-processor.ts (9KB),
          review-processor.ts (7KB), export-processor.ts (8KB),
          analytics-processor.ts (10KB), cleanup-processor.ts (6KB)
        kafka/                               # 4 Kafka consumers
          order-events, inventory-events, product-events, payment-events

  packages/
    shared/
      db/                                    # TypeORM entities (28), migrations, seeders
        entities/                            # User, Product, Order, OrderItem, Review, Category, ...
        migrations/                          # 42 migration files
        seeders/                             # Dev seed data (categories, test products)
      types/                                 # Shared TypeScript types, DTOs, enums
      validators/                            # Zod schemas shared across all apps
      utils/                                 # Money formatting, slug generation, date helpers

    ui/                                      # Shared React component library (Tailwind)
      src/components/                        # 24 components: Button, Input, Modal, Table, Badge, ...

    config/                                  # Shared ESLint, TypeScript, Tailwind configs

    kafka-events/                            # Kafka topic definitions, event schemas (Zod), serializers
```

**Consumption matrix:** storefront imports ui (~35 files), types (~20), validators (~12). seller-dashboard imports ui (~28), types (~18), validators (~10). api imports db (~45 files), types (~30), validators (~25), kafka-events (~15). worker imports db (~32), kafka-events (~12), types (~8).

## Data Flow

### 4 Entry Points

| Entry | Endpoint | Auth | Target |
|-------|----------|------|--------|
| Storefront | Next.js RSC + API routes | JWT (cookie) | API server |
| Seller Dashboard | Next.js RSC + API routes | JWT (cookie) + SellerGuard | API server |
| Public API | REST /api/v1/* | JWT (Bearer) | API server |
| Webhooks | POST /api/v1/webhooks/* | Signature verification | SQS -> Worker |

### 1. Product Search Flow

```
Buyer types query
  -> Storefront debounce (300ms)
  -> GET /api/v1/search?q=...&category=...&price_min=...&sort=relevance
  -> [JwtGuard optional] (logged-in users get personalized results)
  -> SearchService.query()
     -> Elasticsearch multi_match (product_name^3, description, seller_name)
     -> Facet aggregations: category, price_range, rating, seller, shipping
     -> Results: product IDs + scores
  -> ProductService.findByIds() (TypeORM, batch lookup)
  -> Response: products[] + facets{} + pagination{}
  -> Storefront renders with filters sidebar

Error path:
  ES cluster down -> fallback to PostgreSQL ILIKE query (degraded, no facets)
  ES timeout (5s) -> 504, client retries once after 2s
```

### 2. Checkout Flow

```
POST /api/v1/orders (JWT required)
  -> [Transaction] Validate cart -> InventoryService.reserveStock() (Redis DECR per SKU)
     -> Insufficient: 409, release all -> OrderService.create() (PENDING)
     -> PaymentService.createPaymentIntent() (transfer_group, application_fee)
     -> Kafka: order.created -> Response: { orderId, stripeClientSecret }

Client: stripe.confirmPayment(clientSecret) -> /orders/[orderId]/confirmation

Stripe webhook (payment_intent.succeeded):
  -> SQS -> Worker -> OrderService.confirmPayment() -> status: PAID
  -> Per-seller Stripe Connect transfers (split by OrderItem)
  -> InventoryService.confirmReservation() -> Kafka: order.updated, payment.captured
  -> NotificationService: buyer email + seller notification

Failures:
  Payment failed -> PAYMENT_FAILED, stock released after 30min reservation TTL
  Partial capture -> admin review queue
  Webhook replay -> stripe_event_id unique constraint (idempotent)
```

### 3. Real-Time Inventory Flow

```
Stock change -> Kafka: inventory.reserved/released/adjusted -> inventory-processor
  1. Update product_variants.stock_quantity (DB = source of truth)
  2. Redis SET inventory:{sku} {quantity} (60s TTL cache)
  3. stock < threshold -> Kafka: inventory.low_stock -> seller alert
  4. stock == 0 -> ES: product.in_stock=false, flag active carts

Reservation: Redis key reservation:{orderId}:{sku} = qty, 30min TTL
  Confirm: DEL key | Expire: worker releases stock (DB + Redis)
  Atomicity: Redis WATCH + MULTI for decrement
```

### 4. Seller Payout Flow

```
Weekly cron (Mon 02:00) -> BullMQ: calculate-payouts
  Per seller (balance > threshold):
    Aggregate DELIVERED orders (settled > 7d) - fees - refunds - chargebacks
    -> Create payout (PENDING) -> Stripe Connect Transfer -> PROCESSING
    -> Webhook confirms -> COMPLETED -> Kafka: payout.completed -> notification
  Failure: FAILED, retry next cycle | Dispute: held for admin review
```

### Deduplication Layers

| Layer | Mechanism | Scope |
|-------|-----------|-------|
| API | Idempotency-Key header | Order creation, payment |
| Stripe webhooks | stripe_event_id unique constraint | All Stripe events |
| Kafka | Consumer group offset commit | Event processing |
| BullMQ | Job ID dedup | Repeated job enqueue |

## Route / API Structure

[full content: ~120 lines in production]

48 storefront pages + 32 seller dashboard pages + 84 API endpoints across 14 NestJS modules.

Key API groups: /api/v1/auth/* (6), /api/v1/products/* (12), /api/v1/orders/* (10), /api/v1/search/* (4), /api/v1/sellers/* (8), /api/v1/admin/* (14), /api/v1/webhooks/* (4).

Auth chain: JwtGuard -> RolesGuard (buyer/seller/admin) -> SellerGuard (owns resource) -> Rate limiter (Redis sliding window).

## Data Model

28 models, 8 enums. Source: `packages/shared/db/entities/` (42 migrations).

### Enums

| Enum | Values |
|------|--------|
| UserRole | BUYER, SELLER, ADMIN |
| OrderStatus | PENDING, PAID, PROCESSING, SHIPPED, DELIVERED, CANCELLED, REFUNDED |
| PayoutStatus | PENDING, PROCESSING, COMPLETED, FAILED, ON_HOLD |
| ProductStatus | DRAFT, ACTIVE, ARCHIVED, SUSPENDED |
| ReviewStatus | PENDING, APPROVED, REJECTED, FLAGGED |
| ShippingStatus | LABEL_CREATED, PICKED_UP, IN_TRANSIT, DELIVERED, RETURNED |
| NotificationType | EMAIL, IN_APP, PUSH |
| DisputeStatus | OPEN, UNDER_REVIEW, RESOLVED_BUYER, RESOLVED_SELLER, ESCALATED |

### Core Models

**User** -- email (unique), passwordHash (bcrypt, 12 rounds), role (UserRole), emailVerified (boolean), stripeCustomerId (nullable), stripeConnectAccountId (nullable, sellers only), locale (en/de/fr), lastLoginAt. Indexes: @@index([email]), @@index([stripeCustomerId]).

**SellerProfile** -- userId (FK, unique), storeName, storeSlug (unique), description, logoUrl, verified (boolean), verifiedAt, commissionRate (Decimal 5,2, default 12.00), minimumPayoutAmount (Decimal 10,2, default 50.00), averageRating (Decimal 3,2), totalSales (integer). Relations: 1->N Product, 1->N Payout. @@index([storeSlug]).

**Product** -- sellerId (FK), title, slug (unique per seller), description (text), status (ProductStatus), categoryId (FK), basePrice (Decimal 10,2), currency (default EUR). Relations: 1->N ProductVariant, 1->N ProductImage, 1->N Review, N->1 Category. @@unique([sellerId, slug]). @@index([categoryId, status]).

**ProductVariant** -- productId (FK), sku (unique), name (e.g. "Red / XL"), price (Decimal 10,2, nullable = use basePrice), stockQuantity (integer), lowStockThreshold (integer, default 5), weight (Decimal 8,3, nullable), dimensions (JSON, nullable). @@index([sku]).

**Order** -- buyerId (FK), status (OrderStatus), subtotal/shippingTotal/taxTotal/total (Decimal 10,2), currency, stripePaymentIntentId (unique), shippingAddressId (FK), billingAddressId (FK), idempotencyKey (unique), paidAt, shippedAt, deliveredAt, cancelledAt. Relations: 1->N OrderItem, 1->N OrderStatusHistory. @@index([buyerId, status]), @@index([stripePaymentIntentId]).

**OrderItem** -- orderId (FK), productVariantId (FK), sellerId (FK), quantity, unitPrice (Decimal 10,2), totalPrice (Decimal 10,2), platformFee (Decimal 10,2), sellerAmount (Decimal 10,2). @@index([sellerId, orderId]).

**Review** -- buyerId (FK), productId (FK), orderId (FK), rating (smallint, 1-5), title, body (text), status (ReviewStatus), sellerResponse (text, nullable), moderatedAt, moderatedBy (FK, nullable). @@unique([buyerId, productId, orderId]). @@index([productId, status]).

**Payout** -- sellerId (FK), amount (Decimal 10,2), currency, status (PayoutStatus), stripeTransferId (unique, nullable), periodStart/periodEnd (date), orderCount (integer), feeTotal (Decimal 10,2), refundTotal (Decimal 10,2), failureReason (text, nullable). @@index([sellerId, status]).

### Supporting Models (12 additional)

- **Category** -- name, slug, parentId (self-referential, 3 levels max), position
- **ProductImage** -- productId (FK), url, alt, position, isPrimary
- **Address** -- userId (FK), type (SHIPPING/BILLING), street, city, postalCode, country, isDefault
- **OrderStatusHistory** -- orderId (FK), fromStatus, toStatus, changedBy, reason
- **CartItem** -- userId (FK), productVariantId (FK), quantity, expiresAt (72h TTL)
- **Wishlist** -- userId + productId (unique pair)
- **Notification** -- userId (FK), type (NotificationType), title, body, readAt, metadata (JSON)
- **StripeEvent** -- stripeEventId (unique), eventType, processed, payload (JSON)
- **Dispute** -- orderId + buyerId + sellerId, status (DisputeStatus), reason, resolution
- **ShipmentTracking** -- orderId (FK), carrier, trackingNumber, status, events (JSON)
- **SearchSynonym** -- term, synonyms (text[]), admin-managed
- **AuditLog** -- userId, action, entity, entityId, oldValue/newValue (JSON), ip

### Key Patterns

| Pattern | Implementation |
|---------|---------------|
| Idempotency | Idempotency-Key on orders, stripe_event_id unique on webhooks |
| Soft delete | Products: status ARCHIVED (never hard delete, order history integrity) |
| Optimistic locking | Product/variant updates use version column |
| Audit trail | OrderStatusHistory for orders, AuditLog for admin actions |
| Stock reservation | Redis TTL-based (30min), DB is source of truth |
| Split payments | OrderItem-level seller/platform fee calculation |

## Configuration & Environment

[full content: ~70 lines in production]

| Variable | Scope | Secret | Note |
|----------|-------|--------|------|
| DATABASE_URL | api, worker | Yes | RDS PostgreSQL, connection pooling (max 20) |
| REDIS_URL | api, worker | Yes | ElastiCache cluster endpoint |
| KAFKA_BROKERS | api, worker | Yes | MSK bootstrap servers (3 brokers) |
| ELASTICSEARCH_URL | api, worker | Yes | EC2 cluster (3 nodes) |
| STRIPE_SECRET_KEY | api | Yes | Platform account |
| STRIPE_WEBHOOK_SECRET | api | Yes | Endpoint signing secret |
| STRIPE_CONNECT_CLIENT_ID | api | Yes | OAuth for seller onboarding |
| JWT_SECRET | api | Yes | Access token signing (RS256) |
| JWT_REFRESH_SECRET | api | Yes | Refresh token signing |
| AWS_S3_BUCKET | api, worker | No | Product images, exports |
| AWS_SES_REGION | worker | No | eu-central-1 |
| CLOUDFRONT_DISTRIBUTION_ID | api | No | Cache invalidation |

All secrets in AWS Secrets Manager, injected via ECS task definitions. Per-environment: dev (local Docker Compose), staging (separate RDS/ElastiCache), prod (Multi-AZ).

## Security

[full content: ~90 lines in production]

JWT access tokens (15min, RS256) + refresh tokens (7 days, httpOnly cookie, rotation on use). Bcrypt password hashing (12 rounds). Role-based access: BUYER, SELLER, ADMIN with NestJS guards. Stripe webhook signature verification (tolerance: 300s). Rate limiting: Redis sliding window (100 req/min authenticated, 30 req/min anonymous). CORS: storefront + seller-dashboard origins only. Helmet headers (CSP, HSTS, X-Frame-Options). Input validation: Zod schemas + class-validator on all endpoints. SQL injection prevention: TypeORM parameterized queries (no raw SQL). S3 presigned URLs for image uploads (5min expiry, 10MB max). PII: email encrypted at rest (RDS encryption), logs sanitized.

## Constraints & Trade-offs

[full content: ~80 lines in production]

| Decision | Trade-off | Rejected Alternative |
|----------|-----------|---------------------|
| pnpm + Turborepo | Build config complexity | Nx, separate repos |
| NestJS for API | Decorator overhead, learning curve | Express, Fastify |
| TypeORM | Migration tooling quirks | Drizzle, Knex |
| Kafka (MSK) | Ops overhead | RabbitMQ, SQS (no ordering) |
| BullMQ | Redis dependency | Kafka-only consumers |
| Elasticsearch | Extra infra, sync lag | PostgreSQL FTS |
| Stripe Connect | Fee complexity | Manual bank transfers |
| Redis stock reservation | Stale reservations on crash (30min max) | DB row locks |
| Separate Next.js apps | Shared component duplication | Single app + route groups |
| SQS for webhooks | Extra hop | Direct API processing |

## Known Tech Debt

[full content: ~60 lines in production]

**HIGH:**
- No circuit breaker on Elasticsearch calls (cluster failure cascades to API)
- Payout calculation loads all orders into memory (needs cursor-based pagination for large sellers)
- No distributed tracing (planned: OpenTelemetry + Jaeger)
- Kafka consumer lag monitoring not alerting (only CloudWatch metrics, no PagerDuty)

**MEDIUM:** order-processor.ts handles too many state transitions (split planned). Image processing blocks upload response. Search rebuild is full reindex only. Cart expiry polls instead of Redis keyspace notifications.

**LOW:** i18n at 92% coverage (EN placeholders for missing de/fr keys). Admin uses seller-dashboard with role checks. Test coverage: API 74%, storefront 58%, worker 61%.

## Code Hotspots

| File | Size | Why |
|------|------|-----|
| order-processor.ts | 18KB | All order state transitions, payment capture, Kafka events |
| search-indexer.ts | 14KB | Full + incremental index, 6 index mappings |
| payout-processor.ts | 16KB | Fee calculation, Stripe transfers, dispute handling |
| products.service.ts | 22KB | CRUD, variants, images, validation, Elasticsearch sync |
| checkout/page.tsx | 12KB | Multi-seller cart, address selection, Stripe Elements |

---

## Monorepo Structure

10 packages, 2 workspace roots: `apps/` (4 apps), `packages/` (6 shared).

```
turborepo pipeline: build -> lint -> test (parallel per package)
                     ^db:generate (must run before api/worker build)

storefront          -> ui (~35), types (~20), validators (~12)
seller-dashboard    -> ui (~28), types (~18), validators (~10)
api                 -> db (~45), types (~30), validators (~25), kafka-events (~15)
worker              -> db (~32), kafka-events (~12), types (~8)
ui                  -- independent (Tailwind + React primitives)
kafka-events        -- independent (Zod schemas + topic definitions)
config              -- independent (shared ESLint/TS/Tailwind configs)
```

Versioning: all packages at 0.x (pre-1.0), no publishing. Internal workspace references via `workspace:*`.

## Background Jobs

25+ total: 18 BullMQ processors + 4 Kafka consumers + 3 cron jobs.

### BullMQ Queues (Redis-backed)

| Queue | Processor | Concurrency | Retry | Timeout | Priority |
|-------|-----------|-------------|-------|---------|----------|
| orders | order-processor | 5 | 3x exponential (1s, 4s, 16s) | 30s | High |
| payments | payout-processor | 2 | 3x exponential | 60s | High |
| inventory | inventory-processor | 10 | 3x exponential | 15s | High |
| search-index | search-indexer | 3 | 5x exponential (2s base) | 120s | Medium |
| notifications | notification-processor | 10 | 2x linear (5s) | 30s | Medium |
| images | image-processor | 3 | 2x exponential | 60s | Low |
| reviews | review-processor | 2 | 2x exponential | 30s | Low |
| exports | export-processor | 1 | 1x (no retry) | 300s | Low |
| cleanup | cleanup-processor | 1 | 1x | 120s | Low |

### Job Types (25+ total)

- **orders (8):** confirm-payment, update-status, cancel-order, process-refund, calculate-seller-splits, send-order-confirmation, send-shipping-notification, handle-delivery-confirmation
- **payments (4):** calculate-payouts (weekly), process-single-payout, handle-payout-failure, reconcile-stripe-transfers
- **inventory (5):** reserve-stock, release-stock, sync-stock-to-db, low-stock-alert, restock-notification
- **search-index (5):** index-product, remove-product, bulk-reindex, update-product-rating, rebuild-autocomplete
- **notifications (4):** send-email (SES), send-in-app, send-push (FCM), digest-daily (seller summary)
- **images (4):** resize-product-image (5 sizes), generate-thumbnail, optimize-seller-logo, cleanup-orphaned
- **reviews (3):** moderate-review (automated), calculate-product-rating, flag-suspicious
- **exports (3):** generate-order-export (CSV), generate-sales-report (Excel), generate-tax-report
- **cleanup (4):** expire-cart-items (72h), purge-expired-reservations (30min), delete-old-exports (30d), archive-old-notifications (90d)

### Kafka Consumers

| Topic | Consumer Group | Partitions | Handler |
|-------|---------------|------------|---------|
| order.events | bazaar-worker | 6 | Order state changes -> search update, analytics |
| inventory.events | bazaar-worker | 3 | Stock changes -> search update, alerts |
| product.events | bazaar-worker | 6 | Product CRUD -> search index, CDN invalidation |
| payment.events | bazaar-worker | 3 | Payment status -> order update, seller notification |

### Cron Schedule

```
*     expire-cart-items              72h TTL     cart_items
*     purge-expired-reservations     30min TTL   Redis reservation keys
00:00 archive-old-notifications      90d         notifications
02:00 calculate-payouts (Mon)        weekly      orders -> payouts
03:00 generate-sales-report          daily       orders -> S3 export
04:00 delete-old-exports             30d         S3 cleanup
05:00 rebuild-autocomplete           daily       products -> Elasticsearch
```

### Dead Letter Handling

Failed jobs (max retries exceeded) -> `failed` event -> DLQ table (job_id, queue, payload, error, created_at). No automatic retry from DLQ. Weekly admin review. Alert via SQS -> Lambda -> Slack (planned, currently manual CloudWatch check).

## i18n

[full content: ~40 lines in production]

Locales: `en` (default), `de`, `fr`. Libraries: next-intl ^4.7.0 (storefront + seller-dashboard), nestjs-i18n ^11.0.0 (API). URL strategy: `/[locale]/path` prefix. Storefront: 6 JSON files (98-102KB each). Seller dashboard: 6 JSON files (67-71KB each). API: 3 YAML files (error messages, validation). Fallback: missing key -> English. Number/currency formatting: Intl.NumberFormat per locale. Date formatting: Intl.DateTimeFormat per locale. RTL: not supported (no RTL locales planned).

## Webhook Processing

[full content: ~50 lines in production]

| Provider | Events | Auth | Idempotency |
|----------|--------|------|-------------|
| Stripe | payment_intent.succeeded, payment_intent.payment_failed, charge.refunded, account.updated, transfer.created, transfer.failed, charge.dispute.created | Signature (stripe-signature header, 300s tolerance) | stripe_event_id unique constraint |
| Carrier (DHL/DPD) | shipment.tracking.updated | HMAC-SHA256 | tracking_event_id + timestamp |

Flow: Webhook POST -> SQS (immediate 200 response) -> Worker processes from queue. Replay: manual re-enqueue from StripeEvent table (processed=false filter).

## Caching Strategy

[full content: ~50 lines in production]

| Layer | TTL | Invalidation |
|-------|-----|-------------|
| CloudFront (hashed assets) | 1 year | Versioned URLs |
| CloudFront (product images) | 5min | Manual invalidation |
| Redis: inventory | 60s | Atomic on stock change |
| Redis: product catalog | 5min | Kafka product.updated |
| Redis: session | 7 days | Refresh token rotation |
| Redis: category tree | 1h | Admin update |
| Elasticsearch | fresh | Bulk + incremental reindex |

Stampede prevention: Redis SETNX lock (5s), single writer. Target: 95%+ catalog, 99%+ inventory.

## Search

[full content: ~50 lines in production]

Elasticsearch 8.15, 3-node cluster. 6 indices: products (primary), products_autocomplete, sellers, categories, reviews, search_analytics. Product index: ~500K documents, 2 replicas. Sync: Kafka product.events -> search-indexer (BullMQ, 3 concurrency). Autocomplete: edge_ngram tokenizer, completion suggester. Facets: category, price_range, rating, seller, shipping_method, in_stock. Ranking: BM25 + field boosting (title^3, description^1) + recency decay + rating boost. Rebuild: full reindex daily at 05:00 (zero-downtime alias swap). Query timeout: 5s, fallback to PostgreSQL ILIKE.

## Infrastructure Topology

[full content: ~60 lines in production]

All services in AWS eu-central-1 (Frankfurt). VPC with public/private subnets across 3 AZs.

```
[Browser] -> CloudFront -> ALB -> ECS Fargate (storefront x2, seller-dashboard x2, api x2, worker x1)
[Private]  -> RDS PostgreSQL 16 (Multi-AZ) | ElastiCache Redis 7.2 (3 shards)
           -> MSK Kafka 3.6 (3 brokers) | EC2 Elasticsearch (3 nodes)
           -> S3 (images, exports) | SQS (webhooks, email)
[External] -> Stripe Connect | AWS SES | FCM
```

Auto-scaling: ECS on CPU (target 60%) + request count. RDS read replica for analytics. Estimated: ~$1,800/mo (prod).

## Dependency Graph

Strictly unidirectional: apps -> packages, never packages -> apps. Highest coupling: `shared/db` (~77 imports). Entity changes ripple through api + worker.

```
storefront         -> ui (~35), types (~20), validators (~12)
seller-dashboard   -> ui (~28), types (~18), validators (~10)
api                -> db (~45), types (~30), validators (~25), kafka-events (~15)
worker             -> db (~32), kafka-events (~12), types (~8)
ui, kafka-events, config -- independent
```

Cross-package risk: `kafka-events` schema changes require coordinated deploy (api + worker). Mitigation: backward-compatible evolution only (new optional fields, never remove).
