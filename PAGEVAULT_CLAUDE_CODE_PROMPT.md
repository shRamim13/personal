# PageVault — Full Project Brief for Claude Code

---

## 1. PURPOSE & LEARNING GOALS (Read This First)

I am a backend-focused developer with approximately 1 year of professional experience.
I am building this project to:

1. **Learn distributed systems** by building one from scratch — not reading about it.
2. **Understand microservices architecture** — why services are separated, how they communicate, and the real trade-offs.
3. **Learn event-driven design** using RabbitMQ — publishers, consumers, dead-letter queues, retry logic.
4. **Understand agentic AI systems** — MCP tools, Claude API, autonomous task execution, token cost optimisation.
5. **Learn production-grade patterns** — idempotency, JWT rotation, webhook security, Saga pattern.
6. **Practice DevOps fundamentals** — Docker (per service), Kubernetes, GitHub Actions CI/CD.
7. **Build a CV-worthy project** that demonstrates mid-level engineering thinking from a 1-year base.

> This is a **learning project first, product second.**
> I want to understand WHY every decision is made, not just copy code.
> When generating code, always add comments explaining the concept, not just the syntax.

---

## 2. PROJECT OVERVIEW

**Project name:** PageVault
**Tagline:** Your global reading passport

**What it is:**
A book subscription and international ordering platform where users can:
- Sign in with Google (OAuth2)
- Browse and semantically search a book catalog
- Subscribe to reading plans (Free / Reader / Premium) via Stripe
- Order physical books from international sellers
- Chat in real time with an AI agent that can autonomously place orders
- Get email and in-app notifications on every order and subscription event
- Pro users get automatic discounts on every order

**Why this domain:**
Books give every service a clear, real-world reason to exist.
Subscriptions justify Stripe. International orders justify order tracking.
Real-time chat justifies WebSockets. OCR justifies the AI pipeline.
The domain is simple enough to understand but complex enough to need all these patterns.

---

## 3. ARCHITECTURE OVERVIEW

### Type
Microservices monorepo (pnpm workspaces).
Services communicate via:
- **Synchronous:** HTTP REST (via API Gateway)
- **Asynchronous:** RabbitMQ events (topic exchange)
- **Real-time:** Socket.io with Redis adapter

### Services (9 total)
```
1. api-gateway           — Node.js / Express
2. auth-service          — Node.js / Express / TypeORM
3. book-catalog-service  — Node.js / Express / TypeORM
4. order-service         — Node.js / Express / TypeORM
5. subscription-service  — Node.js / Express / TypeORM
6. payment-service       — Node.js / Express / TypeORM
7. notification-service  — Node.js / Express / TypeORM
8. chat-service          — Node.js / Express / Socket.io
9. ai-agent-service      — Python / FastAPI
```

### Infrastructure
```
PostgreSQL   — per-service databases (database-per-service pattern)
Redis        — cache, sessions, Socket.io adapter, rate limit counters
RabbitMQ     — async event bus (topic exchange, durable queues, DLQ)
MinIO        — S3-compatible object storage (book covers, OCR images)
Jaeger       — distributed tracing (OpenTelemetry)
Prometheus   — metrics collection
Grafana      — dashboards (orders/min, error rate, queue depth, latency)
```

### Deployment
```
Dev:         docker-compose.infra.yml (infra only) + nodemon per service
Full local:  docker-compose.yml (all services + infra)
Production:  Kubernetes on Oracle Cloud free tier
CI/CD:       GitHub Actions (lint → test → docker build → k8s deploy)
```

---

## 4. FULL TECH STACK

| Layer              | Technology                          | Notes                                      |
|--------------------|-------------------------------------|--------------------------------------------|
| Language (Node)    | TypeScript 5                        | Strict mode enabled                        |
| Language (AI svc)  | Python 3.11                         | Only for ai-agent-service                  |
| HTTP framework     | Express 5 (Node) / FastAPI (Python) |                                            |
| ORM                | TypeORM                             | Entities, migrations, repositories        |
| Database           | PostgreSQL 16                       | pgvector extension for semantic search     |
| Cache / sessions   | Redis 7 via ioredis                 | Also Socket.io adapter                     |
| Message broker     | RabbitMQ 3.13                       | Topic exchange, durable queues, DLQ        |
| Object storage     | MinIO                               | S3-compatible, local dev                   |
| Auth               | Passport.js + passport-google-oauth20 | + jsonwebtoken, bcryptjs                 |
| Payments           | Stripe                              | Checkout Sessions, webhooks, Coupons API   |
| OCR                | Tesseract via pytesseract           | Python — better accuracy than Node.js      |
| AI / LLM           | Anthropic Claude API                | claude-sonnet-4-20250514, MCP tool calling |
| Vector search      | pgvector                            | Cosine similarity on book embeddings       |
| Real-time          | Socket.io 4 + @socket.io/redis-adapter |                                         |
| Email              | Nodemailer                          | SMTP, HTML templates                       |
| Monorepo           | pnpm workspaces                     | Shared libs/, per-service packages         |
| Containerisation   | Docker (multi-stage Dockerfiles)    | One Dockerfile per service                 |
| Orchestration      | Kubernetes                          | Deployments, Services, ConfigMaps, HPA     |
| CI/CD              | GitHub Actions                      | Per-service path-filtered workflows        |
| Tracing            | OpenTelemetry + Jaeger              | Auto-instrumented HTTP + DB + RabbitMQ     |
| Metrics            | Prometheus + prom-client            | Custom business metrics per service        |
| Dashboards         | Grafana + Loki                      | Traces, metrics, logs in one UI            |
| Seed data          | @faker-js/faker                     | 500 books, 200 users, 1000 orders          |
| Load testing       | k6                                  | 500 concurrent subscription purchases      |
| Frontend           | React 18 + Vite + shadcn/ui + Tailwind |                                         |

---

## 5. MONOREPO FOLDER STRUCTURE

```
pagevault/
├── services/
│   ├── api-gateway/
│   │   ├── src/
│   │   │   ├── middleware/
│   │   │   │   ├── auth.middleware.ts      # JWT verification
│   │   │   │   └── rateLimit.middleware.ts # Redis-backed rate limiting
│   │   │   ├── routes/
│   │   │   │   └── proxy.routes.ts         # http-proxy-middleware routes
│   │   │   └── main.ts
│   │   ├── .env.example
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   ├── auth-service/
│   │   ├── src/
│   │   │   ├── entities/
│   │   │   │   └── User.entity.ts
│   │   │   ├── migrations/
│   │   │   ├── controllers/
│   │   │   │   └── auth.controller.ts
│   │   │   ├── services/
│   │   │   │   └── auth.service.ts
│   │   │   ├── strategies/
│   │   │   │   └── google.strategy.ts      # Passport Google OAuth2
│   │   │   └── main.ts
│   │   ├── .env.example
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   ├── book-catalog-service/
│   │   ├── src/
│   │   │   ├── entities/
│   │   │   │   ├── Book.entity.ts          # includes embedding VECTOR(1536) column
│   │   │   │   ├── Author.entity.ts
│   │   │   │   └── Genre.entity.ts
│   │   │   ├── migrations/
│   │   │   ├── controllers/
│   │   │   ├── services/
│   │   │   │   ├── catalog.service.ts
│   │   │   │   ├── minio.service.ts        # presigned URL upload/download
│   │   │   │   ├── cache.service.ts        # Redis cache with invalidation
│   │   │   │   └── search.service.ts       # pgvector semantic search
│   │   │   └── main.ts
│   │   ├── .env.example
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   ├── order-service/
│   │   ├── src/
│   │   │   ├── entities/
│   │   │   │   ├── Order.entity.ts         # includes OrderStatus enum
│   │   │   │   └── OrderItem.entity.ts
│   │   │   ├── migrations/
│   │   │   ├── controllers/
│   │   │   ├── services/
│   │   │   │   ├── order.service.ts        # state machine + idempotency
│   │   │   │   └── discount.service.ts     # calls subscription-service
│   │   │   ├── publishers/
│   │   │   │   └── order.publisher.ts      # RabbitMQ event publisher
│   │   │   └── main.ts
│   │   ├── .env.example
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   ├── subscription-service/
│   │   ├── src/
│   │   │   ├── entities/
│   │   │   │   ├── Plan.entity.ts
│   │   │   │   ├── Subscription.entity.ts
│   │   │   │   └── DiscountRule.entity.ts
│   │   │   ├── migrations/
│   │   │   ├── controllers/
│   │   │   ├── services/
│   │   │   │   ├── subscription.service.ts
│   │   │   │   └── stripe.service.ts       # Checkout Sessions, Customer Portal
│   │   │   ├── publishers/
│   │   │   │   └── subscription.publisher.ts
│   │   │   └── main.ts
│   │   ├── .env.example
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   ├── payment-service/
│   │   ├── src/
│   │   │   ├── entities/
│   │   │   │   └── Payment.entity.ts       # stripe_event_id UNIQUE for idempotency
│   │   │   ├── migrations/
│   │   │   ├── controllers/
│   │   │   │   └── webhook.controller.ts   # raw body required for sig verification
│   │   │   ├── services/
│   │   │   │   └── payment.service.ts
│   │   │   ├── publishers/
│   │   │   │   └── payment.publisher.ts
│   │   │   └── main.ts
│   │   ├── .env.example
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   ├── notification-service/
│   │   ├── src/
│   │   │   ├── consumers/
│   │   │   │   ├── order.consumer.ts       # consumes order.* events
│   │   │   │   ├── subscription.consumer.ts
│   │   │   │   └── payment.consumer.ts
│   │   │   ├── channels/
│   │   │   │   ├── email.channel.ts        # Nodemailer
│   │   │   │   └── inapp.channel.ts        # Socket.io event push
│   │   │   ├── templates/
│   │   │   │   └── *.html                  # email HTML templates
│   │   │   └── main.ts
│   │   ├── .env.example
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   ├── chat-service/
│   │   ├── src/
│   │   │   ├── entities/
│   │   │   │   └── Message.entity.ts
│   │   │   ├── migrations/
│   │   │   ├── gateway/
│   │   │   │   └── chat.gateway.ts         # Socket.io event handlers
│   │   │   ├── services/
│   │   │   │   ├── chat.service.ts
│   │   │   │   └── intent.classifier.ts    # keyword routing before AI call
│   │   │   └── main.ts
│   │   ├── .env.example
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   └── ai-agent-service/                   # PYTHON SERVICE
│       ├── app/
│       │   ├── routers/
│       │   │   ├── ocr.py                  # OCR endpoint
│       │   │   ├── enrich.py               # genre + embedding enrichment
│       │   │   └── agent.py                # MCP tool server + Claude API calls
│       │   ├── tools/
│       │   │   ├── search_books.py
│       │   │   ├── check_availability.py
│       │   │   ├── place_order.py
│       │   │   ├── recommend_books.py
│       │   │   ├── detect_genre.py
│       │   │   └── get_order_status.py
│       │   ├── services/
│       │   │   ├── ocr_service.py          # Tesseract pipeline
│       │   │   ├── embedding_service.py    # vector generation
│       │   │   └── cost_optimizer.py       # prompt cache + context compression
│       │   └── main.py
│       ├── requirements.txt
│       ├── .env.example
│       └── Dockerfile
│
├── libs/                                   # shared Node.js code
│   ├── types/
│   │   ├── index.ts                        # shared TS interfaces (User, Book, Order...)
│   │   └── events.ts                       # RabbitMQ event payload types
│   ├── rabbitmq/
│   │   ├── client.ts                       # connection + channel management
│   │   ├── publisher.ts                    # publish with persistent flag
│   │   └── consumer.ts                     # consume with manual ack + DLQ nack
│   └── logger/
│       └── index.ts                        # Winston + OTel trace context injection
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Landing.tsx
│   │   │   ├── Discover.tsx               # semantic search + book grid
│   │   │   ├── Subscriptions.tsx          # plan cards + Stripe redirect
│   │   │   ├── OrderTracking.tsx          # order list + real-time status
│   │   │   ├── Dashboard.tsx              # user profile + reading history
│   │   │   └── Admin.tsx                  # book CRUD + order management
│   │   ├── components/
│   │   └── App.tsx
│   └── package.json
│
├── infra/
│   ├── k8s/
│   │   ├── namespace.yaml
│   │   ├── configmaps/                    # one ConfigMap per service
│   │   ├── secrets/                       # one Secret per service (gitignored values)
│   │   ├── deployments/                   # one Deployment yaml per service
│   │   ├── services/                      # one Service yaml per service
│   │   └── hpa/                           # HorizontalPodAutoscaler configs
│   ├── monitoring/
│   │   ├── prometheus.yml
│   │   ├── grafana/
│   │   │   └── dashboards/
│   │   │       └── pagevault.json
│   │   └── loki/
│   └── scripts/
│       ├── seed.ts                        # Faker.js — 500 books, 200 users, 1000 orders
│       └── load-test.js                   # k6 — 500 concurrent subscription purchases
│
├── .github/
│   └── workflows/
│       ├── ci.yml                         # global lint + typecheck
│       ├── auth-service.yml               # path filter: services/auth-service/**
│       ├── book-catalog-service.yml
│       ├── order-service.yml
│       ├── subscription-service.yml
│       ├── payment-service.yml
│       ├── notification-service.yml
│       ├── chat-service.yml
│       ├── ai-agent-service.yml
│       └── api-gateway.yml
│
├── docker-compose.infra.yml               # infra only — use during dev
├── docker-compose.yml                     # all services + infra — full local run
├── pnpm-workspace.yaml
├── tsconfig.base.json                     # base TS config extended by all services
├── .eslintrc.js                           # shared ESLint config
├── DAILY_LOG.md                           # 2 lines per session
└── PAGEVAULT_PRD.md                       # full project reference
```

---

## 6. SERVICE-BY-SERVICE SPECIFICATION

---

### 6.1 API Gateway

**Port:** 3000
**Purpose:** Single entry point. JWT validation. Rate limiting. Reverse proxy.

**Key rules:**
- Zero business logic. Only routing and auth middleware.
- JWT is verified HERE and nowhere else. Downstream services trust `X-User-Id` header.
- Stripe webhook route (`/api/payments/webhook`) must be PUBLIC — no JWT check, no body parsing.
- WebSocket upgrade requests must be proxied to chat-service correctly.

**Environment variables:**
```
PORT=3000
JWT_SECRET=
REDIS_URL=redis://redis:6379
AUTH_SERVICE_URL=http://auth-service:3001
CATALOG_SERVICE_URL=http://book-catalog-service:3002
ORDER_SERVICE_URL=http://order-service:3003
SUBSCRIPTION_SERVICE_URL=http://subscription-service:3004
PAYMENT_SERVICE_URL=http://payment-service:3005
NOTIFICATION_SERVICE_URL=http://notification-service:3006
CHAT_SERVICE_URL=http://chat-service:3007
AI_AGENT_SERVICE_URL=http://ai-agent-service:8000
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX=100
```

**Rate limiting strategy:**
- Key: `ratelimit:${userId || ip}`
- Window: 60 seconds, max 100 requests
- Store: Redis with 60s TTL, increment on each request
- Over limit: return 429 with Retry-After header

---

### 6.2 Auth Service

**Port:** 3001
**Database:** `pagevault_auth` (PostgreSQL)
**Purpose:** Identity. Issues and manages JWT pairs.

**Endpoints:**
```
POST   /auth/register          — email + password registration
POST   /auth/login             — email + password login
POST   /auth/refresh           — exchange refresh token for new access token
POST   /auth/logout            — invalidate refresh token in Redis
GET    /auth/me                — return current user from JWT
GET    /auth/google            — start Google OAuth2 flow
GET    /auth/google/callback   — Google OAuth2 callback
```

**JWT strategy:**
- Access token: 15-minute expiry, signed with JWT_SECRET, payload: `{ sub: userId, email, plan }`
- Refresh token: 7-day expiry, stored in Redis as `refresh:${userId}:${tokenId}` with 7d TTL
- Rotation: on refresh — delete old Redis key, issue new refresh token, issue new access token
- If stolen refresh token used twice: second use finds key deleted → 401, user must re-login

**TypeORM User entity:**
```typescript
// All columns must be defined here exactly:
id: UUID (primary, gen_random_uuid())
email: varchar(255) unique not null
password: varchar(255) nullable          // null for OAuth-only users
name: varchar(255) not null
avatar_url: varchar(500) nullable
google_id: varchar(255) unique nullable  // null for email-only users
plan: enum('free','reader','premium') default 'free'
created_at: timestamp default now()
updated_at: timestamp default now()
```

**Environment variables:**
```
PORT=3001
DATABASE_URL=postgresql://postgres:password@postgres:5432/pagevault_auth
REDIS_URL=redis://redis:6379
JWT_SECRET=
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_CALLBACK_URL=http://localhost:3000/api/auth/google/callback
```

---

### 6.3 Book Catalog Service

**Port:** 3002
**Database:** `pagevault_catalog` (PostgreSQL + pgvector extension)
**Purpose:** All book data, images, search, OCR pipeline trigger.

**Endpoints:**
```
GET    /books                  — list books (paginated, Redis cached)
GET    /books/:id              — get book by ID
POST   /books                  — create book (admin)
PUT    /books/:id              — update book (admin, invalidates cache)
DELETE /books/:id              — delete book (admin)
POST   /books/search           — semantic search via pgvector
GET    /books/genre/:genreId   — books by genre
POST   /books/:id/upload-cover — Multer → MinIO → update cover_url
POST   /books/:id/ocr-enrich   — trigger OCR pipeline on cover image
GET    /genres                 — list all predefined genres
GET    /authors                — list authors
```

**TypeORM Book entity:**
```typescript
id: UUID primary key
title: varchar(500) not null
author_id: UUID FK → authors.id
genre_id: UUID FK → genres.id
description: text
isbn: varchar(20) unique nullable
cover_url: varchar(500) nullable       // MinIO object URL
price: decimal(10,2)
stock: integer default 0
embedding: column type 'vector(1536)'  // pgvector — semantic search
search_vector: column type 'tsvector'  // PostgreSQL full-text search
created_at, updated_at: timestamps
```

**MinIO integration:**
- Bucket name: `pagevault-books`
- On cover upload: `multer` receives file in memory → `minio.putObject()` → store URL as `cover_url`
- Presigned GET URLs: generated on read, valid for 1 hour (not permanent public URLs)
- Environment: `MINIO_ENDPOINT`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `MINIO_BUCKET`

**Cache strategy:**
- Cache key: `books:list:page${page}:limit${limit}:genre${genreId || 'all'}`
- TTL: 300 seconds (5 minutes)
- Invalidation: on any book create/update/delete → `SCAN` Redis for `books:list:*` → `DEL` all matches
- Never use `KEYS *` in production — use `SCAN` with cursor

**Semantic search flow:**
1. Client sends POST /books/search with `{ query: "desert survival politics" }`
2. Service calls ai-agent-service POST /enrich/embed with the query text
3. Gets back a float32 array (1536 dimensions)
4. Runs: `SELECT * FROM books ORDER BY embedding <-> $1::vector LIMIT 10`
5. Returns ranked results

**Environment variables:**
```
PORT=3002
DATABASE_URL=postgresql://postgres:password@postgres:5432/pagevault_catalog
REDIS_URL=redis://redis:6379
MINIO_ENDPOINT=http://minio:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET=pagevault-books
AI_AGENT_URL=http://ai-agent-service:8000
```

---

### 6.4 Order Service

**Port:** 3003
**Database:** `pagevault_orders` (PostgreSQL)
**Purpose:** Order lifecycle. Idempotent creation. State machine. Event publisher.

**Endpoints:**
```
POST   /orders                 — create order (idempotency key required)
GET    /orders                 — list user's orders
GET    /orders/:id             — get order details
PATCH  /orders/:id/status      — advance order state (admin/system)
DELETE /orders/:id             — cancel order
GET    /orders/user/:userId    — orders for specific user (internal)
```

**Order status state machine:**
```
PENDING    — created, awaiting payment confirmation
CONFIRMED  — payment received (payment.success event consumed)
SHIPPED    — dispatched, tracking number added
DELIVERED  — received by customer (terminal)
CANCELLED  — can transition from any non-terminal state (terminal)
```

**Idempotency implementation:**
- Client sends header: `Idempotency-Key: <uuid>`
- Before creating: check Redis key `idempotency:order:${key}` — if exists return cached response
- After creating: store `idempotency:order:${key}` = `{ orderId, status }` with 24hr TTL
- Return 200 (not 201) on duplicate requests

**TypeORM Order entity:**
```typescript
id: UUID primary key
user_id: UUID not null (from JWT, not FK — services don't share DBs)
book_id: UUID not null
quantity: integer default 1
base_price: decimal(10,2)
discount_percentage: decimal(5,2) default 0
final_price: decimal(10,2)
status: enum OrderStatus
idempotency_key: varchar(255) unique
shipping_address: jsonb
tracking_number: varchar(100) nullable
created_at, updated_at: timestamps
```

**RabbitMQ events published:**
```typescript
// Exchange: pagevault.events (topic)
// Routing key: order.placed
{
  eventType: 'order.placed',
  orderId: string,
  userId: string,
  bookTitle: string,
  finalPrice: number,
  shippingAddress: object,
  timestamp: ISO string
}
// Also: order.confirmed, order.shipped, order.delivered, order.cancelled
```

**Discount flow:**
- On order creation: call GET `subscription-service:3004/subscriptions/user/${userId}/discount`
- Returns `{ discountPercentage: 20 }` for Premium, `{ discountPercentage: 0 }` otherwise
- Apply: `finalPrice = basePrice * (1 - discountPercentage / 100)`

**Environment variables:**
```
PORT=3003
DATABASE_URL=postgresql://postgres:password@postgres:5432/pagevault_orders
REDIS_URL=redis://redis:6379
RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672
SUBSCRIPTION_SERVICE_URL=http://subscription-service:3004
```

---

### 6.5 Subscription Service

**Port:** 3004
**Database:** `pagevault_subscriptions` (PostgreSQL)
**Purpose:** Plan state, Stripe billing, discount rules.

**Endpoints:**
```
GET    /subscriptions/plans           — list all plans with prices
POST   /subscriptions/checkout        — create Stripe Checkout Session
GET    /subscriptions/me              — current user's active subscription
POST   /subscriptions/cancel          — cancel subscription
GET    /subscriptions/user/:id/discount — return discount % for user (internal)
GET    /subscriptions/portal          — Stripe Customer Portal URL
```

**Plans (seed these):**
```
free:    $0/month,   limit: 2 orders/month,   discount: 0%
reader:  $9.99/month, limit: 10 orders/month, discount: 0%
premium: $24.99/month, limit: unlimited,      discount: 20%
```

**Stripe Checkout flow:**
1. POST /subscriptions/checkout with `{ planId }`
2. Find or create Stripe Customer for this user (store stripe_customer_id on user via auth-service call)
3. Create Stripe CheckoutSession: `mode: 'subscription'`, `price: STRIPE_PRICE_ID_FOR_PLAN`
4. Return `{ checkoutUrl }` — frontend redirects user
5. Stripe sends `checkout.session.completed` webhook to payment-service
6. Payment-service publishes `payment.success` to RabbitMQ
7. Subscription-service consumes `payment.success` → activates subscription

**Webhook events subscription-service consumes from RabbitMQ:**
- `payment.success` — activate/renew subscription
- `payment.failed` — mark subscription as past_due

**CRITICAL — Stripe webhook security in payment-service:**
```typescript
// MUST use rawBody — do NOT let Express parse JSON before this
app.post('/webhook',
  express.raw({ type: 'application/json' }), // raw body
  (req, res) => {
    const sig = req.headers['stripe-signature'];
    const event = stripe.webhooks.constructEvent(
      req.body,          // raw Buffer, not parsed object
      sig,
      process.env.STRIPE_WEBHOOK_SECRET
    );
    // process event...
  }
);
```

**Discount rule entity:**
```typescript
id: UUID
plan: enum('free','reader','premium')
discount_percentage: decimal(5,2)
active: boolean default true
```

**Environment variables:**
```
PORT=3004
DATABASE_URL=postgresql://postgres:password@postgres:5432/pagevault_subscriptions
RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PRICE_ID_FREE=price_...
STRIPE_PRICE_ID_READER=price_...
STRIPE_PRICE_ID_PREMIUM=price_...
AUTH_SERVICE_URL=http://auth-service:3001
```

---

### 6.6 Payment Service

**Port:** 3005
**Database:** `pagevault_payments` (PostgreSQL)
**Purpose:** Process Stripe webhooks. Record every transaction. Publish payment events.

**Endpoints:**
```
POST   /webhook                — Stripe webhook receiver (PUBLIC, raw body)
GET    /payments/user/:userId  — payment history for user (protected)
```

**CRITICAL — Idempotent webhook processing:**
```typescript
// payments table has: stripe_event_id VARCHAR(255) UNIQUE
// Before inserting:
const existing = await paymentRepo.findOne({ where: { stripeEventId: event.id } });
if (existing) {
  return res.status(200).json({ received: true }); // acknowledge duplicate, do nothing
}
// Insert new record, then publish to RabbitMQ
```

**Payment entity:**
```typescript
id: UUID primary key
stripe_event_id: varchar(255) UNIQUE    // prevents duplicate processing
stripe_payment_intent_id: varchar(255)
user_id: UUID
amount: integer                          // in cents (Stripe standard)
currency: varchar(10) default 'usd'
status: enum('succeeded','failed','refunded')
metadata: jsonb                          // store plan, order reference, etc.
created_at: timestamp
```

**RabbitMQ events published:**
- `payment.success` — on `payment_intent.succeeded` webhook
- `payment.failed` — on `payment_intent.payment_failed` webhook

**Environment variables:**
```
PORT=3005
DATABASE_URL=postgresql://postgres:password@postgres:5432/pagevault_payments
RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

---

### 6.7 Notification Service

**Port:** 3006 (internal only — no external routes)
**Purpose:** Pure RabbitMQ consumer. No HTTP endpoints except health check.

**Consumers:**
```
Queue: notifications.orders       — binds to order.*
Queue: notifications.subscriptions — binds to subscription.*
Queue: notifications.payments     — binds to payment.*
```

**Dead-letter queue setup:**
```typescript
// Main queue declaration:
channel.assertQueue('notifications.orders', {
  durable: true,
  arguments: {
    'x-dead-letter-exchange': 'dlx.pagevault',
    'x-message-ttl': 60000,          // move to DLQ after 60s if not acked
  }
});

// DLX declaration:
channel.assertExchange('dlx.pagevault', 'direct', { durable: true });
channel.assertQueue('dlq.notifications', { durable: true });
channel.bindQueue('dlq.notifications', 'dlx.pagevault', 'notifications.orders');
```

**Retry with exponential backoff:**
```typescript
const MAX_RETRIES = 5;
const retryDelay = (attempt: number) => Math.pow(2, attempt) * 1000; // 1s,2s,4s,8s,16s

// On processing failure:
const retryCount = (msg.properties.headers['x-retry-count'] || 0) + 1;
if (retryCount > MAX_RETRIES) {
  channel.nack(msg, false, false); // send to DLQ
} else {
  setTimeout(() => {
    channel.publish(exchange, routingKey, msg.content, {
      headers: { 'x-retry-count': retryCount }
    });
    channel.ack(msg);
  }, retryDelay(retryCount));
}
```

**Idempotent email sending:**
```typescript
// Before sending email:
const key = `notification:sent:${eventType}:${eventId}`;
const alreadySent = await redis.get(key);
if (alreadySent) return channel.ack(msg);
// Send email
await redis.setex(key, 86400, '1'); // 24hr TTL
channel.ack(msg);
```

**Environment variables:**
```
PORT=3006
RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672
REDIS_URL=redis://redis:6379
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
FROM_EMAIL=noreply@pagevault.com
CHAT_SERVICE_URL=http://chat-service:3007
```

---

### 6.8 Chat Service

**Port:** 3007
**Database:** `pagevault_chat` (PostgreSQL)
**Purpose:** Real-time WebSocket chat. Intent classification. AI agent bridge.

**Socket.io events (server → client):**
```
message:new         — new chat message
message:history     — array of past messages on connect
notification:push   — in-app notification from notification-service
agent:thinking      — AI agent is processing (show typing indicator)
agent:response      — AI agent response received
```

**Socket.io events (client → server):**
```
message:send        — { content: string }
room:join           — { userId: string }
```

**Intent classifier (before AI call):**
```typescript
// Level 1 — instant, free
const patterns = [
  { regex: /is (.+) (available|in stock)/i, handler: 'checkAvailability' },
  { regex: /track(ing)? (order|#)?\s*([A-Z0-9-]+)/i, handler: 'trackOrder' },
  { regex: /what (plans|subscriptions)/i, handler: 'listPlans' },
  { regex: /my orders/i, handler: 'listUserOrders' },
];

// If no pattern matches → escalate to Claude API
```

**Redis adapter setup:**
```typescript
import { createAdapter } from '@socket.io/redis-adapter';
import { createClient } from 'redis';

const pubClient = createClient({ url: process.env.REDIS_URL });
const subClient = pubClient.duplicate();
await Promise.all([pubClient.connect(), subClient.connect()]);
io.adapter(createAdapter(pubClient, subClient));
// Now multiple chat-service instances share state
```

**Message entity:**
```typescript
id: UUID
user_id: UUID
room_id: varchar(255)      // format: "user:{userId}"
content: text
role: enum('user','agent')
created_at: timestamp
```

**Environment variables:**
```
PORT=3007
DATABASE_URL=postgresql://postgres:password@postgres:5432/pagevault_chat
REDIS_URL=redis://redis:6379
AI_AGENT_URL=http://ai-agent-service:8000
JWT_SECRET=                            // for socket auth middleware
```

---

### 6.9 AI Agent Service (Python)

**Port:** 8000
**Language:** Python 3.11 + FastAPI
**Purpose:** OCR, embedding generation, genre detection, MCP tools, Claude API.

**Endpoints:**
```
POST   /ocr/extract            — image URL → raw text via Tesseract
POST   /enrich/genre           — title+description → genre classification
POST   /enrich/embed           — text → float32 vector (1536 dims)
POST   /agent/chat             — user message + context → agent response via Claude + MCP
GET    /health                 — health check
```

**OCR pipeline:**
```python
# app/services/ocr_service.py
import pytesseract
from PIL import Image, ImageEnhance, ImageFilter
import httpx

async def extract_text_from_url(image_url: str) -> str:
    async with httpx.AsyncClient() as client:
        response = await client.get(image_url)
    image = Image.open(io.BytesIO(response.content))
    # preprocess: convert to grayscale, increase contrast
    image = image.convert('L')
    image = ImageEnhance.Contrast(image).enhance(2.0)
    text = pytesseract.image_to_string(image, lang='eng')
    return text.strip()
```

**Claude API — genre detection with structured output:**
```python
import anthropic

client = anthropic.Anthropic()

GENRES = ['fantasy','sci-fi','mystery','thriller','romance','history',
          'biography','self-help','science','philosophy','horror','literary-fiction']

async def detect_genre(title: str, description: str) -> dict:
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=256,
        system="You are a book genre classifier. Return ONLY valid JSON.",
        messages=[{
            "role": "user",
            "content": f"Classify this book. Title: {title}. Description: {description}. "
                      f"Return JSON: {{\"genre\": \"<one of: {', '.join(GENRES)}>\", \"confidence\": <0-1>}}"
        }]
    )
    return json.loads(response.content[0].text)
```

**MCP tools — place_order example:**
```python
# tools/place_order.py
async def place_order(user_id: str, book_id: str, shipping_address: dict) -> dict:
    """
    MCP tool: autonomously place an order on behalf of the user.
    Calls order-service REST API.
    """
    import httpx, uuid
    async with httpx.AsyncClient() as client:
        response = await client.post(
            f"{ORDER_SERVICE_URL}/orders",
            json={"bookId": book_id, "shippingAddress": shipping_address},
            headers={
                "X-User-Id": user_id,
                "Idempotency-Key": str(uuid.uuid4())
            }
        )
    return response.json()
```

**Token cost optimisation:**
```python
# Prompt caching — mark system prompt as cacheable
system_with_cache = {
    "type": "text",
    "text": SYSTEM_PROMPT,           # tool definitions + business rules
    "cache_control": {"type": "ephemeral"}  # cached for 5 min, billed at 10%
}

# Context compression — summarise user history before injection
def compress_user_context(orders: list, reading_history: list) -> str:
    if not orders:
        return "New user, no purchase history."
    genres = Counter(o['genre'] for o in reading_history).most_common(3)
    avg_spend = sum(o['price'] for o in orders) / len(orders)
    return f"User has {len(orders)} orders. Top genres: {genres}. Avg spend: ${avg_spend:.2f}."
```

**requirements.txt:**
```
fastapi==0.111.0
uvicorn==0.29.0
anthropic==0.28.0
pytesseract==0.3.13
Pillow==10.3.0
httpx==0.27.0
pydantic==2.7.0
opentelemetry-fastapi==0.45b0
opentelemetry-sdk==1.24.0
psycopg2-binary==2.9.9
redis==5.0.4
```

**Environment variables:**
```
PORT=8000
ANTHROPIC_API_KEY=
ORDER_SERVICE_URL=http://order-service:3003
CATALOG_SERVICE_URL=http://book-catalog-service:3002
SUBSCRIPTION_SERVICE_URL=http://subscription-service:3004
POSTGRES_URL=postgresql://postgres:password@postgres:5432/pagevault_catalog
REDIS_URL=redis://redis:6379
```

---

## 7. SHARED INFRASTRUCTURE CONFIG

### docker-compose.infra.yml (run this first, always leave it running)
```yaml
# Services to include:
# postgres (port 5432) — with healthcheck
# redis (port 6379) — with healthcheck
# rabbitmq (ports 5672, 15672 management UI) — with healthcheck
# minio (ports 9000, 9001 console) — with healthcheck
# jaeger (ports 16686 UI, 4317 OTel gRPC) — all-in-one image
# prometheus (port 9090)
# grafana (port 3000 — NOTE: conflicts with gateway in full compose)
```

### RabbitMQ topology (create on startup):
```typescript
// Exchange:
channel.assertExchange('pagevault.events', 'topic', { durable: true });

// Dead letter exchange:
channel.assertExchange('dlx.pagevault', 'direct', { durable: true });

// Queues:
channel.assertQueue('notifications.orders', {
  durable: true,
  arguments: { 'x-dead-letter-exchange': 'dlx.pagevault' }
});
channel.assertQueue('notifications.subscriptions', { durable: true });
channel.assertQueue('notifications.payments', { durable: true });
channel.assertQueue('subscriptions.payments', { durable: true });
channel.assertQueue('orders.payments', { durable: true });
channel.assertQueue('dlq.notifications', { durable: true });

// Bindings:
channel.bindQueue('notifications.orders', 'pagevault.events', 'order.*');
channel.bindQueue('notifications.subscriptions', 'pagevault.events', 'subscription.*');
channel.bindQueue('notifications.payments', 'pagevault.events', 'payment.*');
channel.bindQueue('subscriptions.payments', 'pagevault.events', 'payment.*');
channel.bindQueue('orders.payments', 'pagevault.events', 'payment.*');
channel.bindQueue('dlq.notifications', 'dlx.pagevault', 'notifications.orders');
```

---

## 8. GITHUB ACTIONS CI/CD

### Global CI (`.github/workflows/ci.yml`):
```yaml
on: [push, pull_request]
jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install
      - run: pnpm -r lint
      - run: pnpm -r typecheck
```

### Per-service CI (example: `.github/workflows/auth-service.yml`):
```yaml
on:
  push:
    paths:
      - 'services/auth-service/**'
      - 'libs/**'
jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install
      - run: pnpm --filter auth-service build
      - run: pnpm --filter auth-service test

  docker:
    needs: ci
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          context: ./services/auth-service
          push: true
          tags: ghcr.io/${{ github.repository }}/auth-service:latest

  deploy:
    needs: docker
    runs-on: ubuntu-latest
    steps:
      - run: |
          kubectl rollout restart deployment/auth-service \
            --namespace=pagevault
```

---

## 9. MULTI-STAGE DOCKERFILE TEMPLATE

Every Node.js service uses this pattern:

```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
RUN npm install -g pnpm
COPY pnpm-workspace.yaml package.json pnpm-lock.yaml ./
COPY libs/ ./libs/
COPY services/auth-service/package.json ./services/auth-service/
RUN pnpm install --frozen-lockfile
COPY services/auth-service/ ./services/auth-service/
RUN pnpm --filter auth-service build

# Stage 2: Production
FROM node:20-alpine AS production
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/services/auth-service/dist ./dist
COPY --from=builder /app/services/auth-service/node_modules ./node_modules
EXPOSE 3001
CMD ["node", "dist/main.js"]
```

Python service (ai-agent-service):
```dockerfile
FROM python:3.11-slim AS production
WORKDIR /app
RUN apt-get update && apt-get install -y tesseract-ocr && rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ ./app/
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 10. OPENTELEMETRY SETUP (all Node services)

Add to `main.ts` BEFORE any other imports:

```typescript
// otel.ts — import this first in main.ts
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-grpc';

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter({
    url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT || 'http://jaeger:4317',
  }),
  instrumentations: [getNodeAutoInstrumentations()],
  serviceName: process.env.SERVICE_NAME || 'unknown-service',
});

sdk.start();
```

---

## 11. HOW TO WORK WITH CLAUDE CODE

### Before each session, paste this at the top:
```
I am building PageVault — a book subscription + international ordering platform.
Monorepo: pnpm workspaces. Services: api-gateway, auth, book-catalog, order,
subscription, payment, notification, chat, ai-agent (Python/FastAPI).
Stack: Node.js + TypeScript + TypeORM + PostgreSQL + Redis + RabbitMQ +
MinIO + Socket.io + Claude API + MCP + pgvector + Tesseract OCR.
Infra: Docker per service, Kubernetes Oracle Cloud, GitHub Actions CI/CD,
OpenTelemetry + Jaeger + Prometheus + Grafana.

Current week: [UPDATE]
Current task: [UPDATE — be specific]
Current file I am working on: [UPDATE — paste path]
Error/question: [UPDATE — paste error or describe problem]
```

### Rules for Claude Code sessions:
1. Always add comments explaining WHY, not just WHAT — this is a learning project.
2. Never generate a migration — I write migrations manually to understand the schema.
3. Never generate Stripe webhook handler without explaining signature verification.
4. Always use TypeScript strict mode — no `any` types without a comment explaining why.
5. Follow the folder structure defined in this document exactly.
6. All env vars must come from `process.env` — never hardcode values.
7. Every service must have a `/health` GET endpoint returning `{ status: 'ok', service: 'auth-service' }`.

---

## 12. LEARNING CHECKPOINTS (verify understanding before moving on)

Before leaving each service, answer these out loud:

**Auth:** How does refresh token rotation prevent token theft? What happens if two requests use the same refresh token simultaneously?

**Catalog:** Why use pgvector instead of LIKE queries for search? What is an embedding in plain English?

**Order:** What is an idempotency key? What happens without it if the network drops mid-request?

**Subscription:** Why does Stripe send webhooks instead of you querying payment status? Why must you use raw body for signature verification?

**Payment:** What is at-least-once delivery? Why does duplicate webhook processing need a unique constraint?

**Notification:** What is a dead-letter queue? What happens to an undeliverable message without one?

**Chat:** Why does Socket.io need a Redis adapter for horizontal scaling? What happens without it?

**AI Agent:** What is MCP? How is an AI agent with tools different from a simple chatbot?

**Observability:** What is a distributed trace? How does a trace ID cross service boundaries?

---

*End of project brief. Keep this file at the repo root. Update "Current week" and "Current task" before each Claude Code session.*
