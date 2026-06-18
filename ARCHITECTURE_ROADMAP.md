# PageVault — Architecture & System Design Roadmap

> **How to use this file:** This is the build plan + system design reference for PageVault.
> Read it before each session. The PRD (`PAGEVAULT_PRD_FINAL_V2`) is the *what*; this file is the *how* and the *in-what-order*.
> Build philosophy: **each service standalone first, then wire into the microservices mesh.**

---

## 0. THE STRATEGY (read this first)

We are short on time and building with an AI agent. The human (you) makes decisions and checks output; the agent writes code. To stay fast and safe:

1. **Build in dependency order, one service at a time.** Never build all 9 at once.
2. **Each service must run STANDALONE before it joins the mesh.** Own DB, own HTTP, `/health`, dependencies mocked/stubbed.
3. **Integrate async (RabbitMQ) + gateway only after a service works alone.**
4. **Vertical slices over horizontal layers.** Get one full path working end-to-end before adding breadth.
5. **Core first (services 1–6), stretch later (7–9).** A complete 6-service system + AI demo beats 9 half-built ones.

```
Phase A  Foundation         infra + shared libs
Phase B  Standalone slices  build services 1-by-1, each runs ALONE
Phase C  Integration        wire RabbitMQ events + gateway
Phase D  AI + real-time     chat + ai-agent (the demo)
Phase E  Polish             frontend, observability, K8s, CI/CD
```

---

## 1. SYSTEM ARCHITECTURE (the big picture)

```
                          ┌─────────────┐
                          │   Browser   │  React + Vite + Socket.io client
                          └──────┬──────┘
                                 │ HTTPS
                          ┌──────▼───────────────────────────────┐
                          │           API GATEWAY :3000           │
                          │  JWT verify · RBAC · rate limit ·     │
                          │  correlation-id · reverse proxy       │
                          └──┬───────┬───────┬───────┬─────┬──────┘
            ┌────────────────┘       │       │       │     └────────────┐
            ▼                        ▼       ▼       ▼                  ▼
   ┌─────────────┐         ┌──────────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
   │ auth :3001  │         │ catalog:3002 │ │order:3003│ │ sub:3004 │ │chat :3007│
   └──────┬──────┘         └──────┬───────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘
          │ pg                    │ pg+pgvec     │ pg         │ pg         │ pg
          ▼                       ▼              ▼            ▼            ▼
   ┌──────────────────────────────────────────────────────────────────────────┐
   │  PostgreSQL (database-per-service)   Redis (cache/session/adapter)         │
   └──────────────────────────────────────────────────────────────────────────┘

   ASYNC EVENT BUS (no service calls another's DB):
   ┌──────────────────────────────────────────────────────────────────────────┐
   │  RabbitMQ  topic exchange "pagevault.events" + DLX "dlx.pagevault"         │
   │                                                                            │
   │  order/sub/payment ──(outbox worker)──▶ exchange ──▶ notification :3006    │
   │                                                  └──▶ subscription (renew)  │
   └──────────────────────────────────────────────────────────────────────────┘

   AI LAYER:
   ┌──────────────────────────────────────────────────────────────────────────┐
   │  payment :3005  (Stripe webhooks, raw body)                                │
   │  ai-agent :8000 (Python/FastAPI) — OCR, embeddings, MCP tools, Claude API  │
   │  MinIO (covers)   Jaeger (traces)   Prometheus+Grafana (metrics/dashboards)│
   └──────────────────────────────────────────────────────────────────────────┘
```

**Two communication rules that define the whole system:**
- **Synchronous** (request needs an answer now): HTTP via gateway, or service→service direct for internal lookups (e.g. order→subscription for discount).
- **Asynchronous** (fire-and-forget facts): RabbitMQ events via the **Transactional Outbox**. The DB is the source of truth; RabbitMQ is eventually consistent with it.

---

## 2. THE STANDALONE-FIRST METHOD (why and how)

**Why not build microservices wired-up from day 1?** Because then nothing works until *everything* works. You'd debug 9 services and a message bus simultaneously. Instead:

**Standalone phase (per service):**
- Service boots with only `docker-compose.infra.yml` running (Postgres, Redis, RabbitMQ, MinIO).
- All cross-service calls are **stubbed** (return a hardcoded value) or **mocked**.
- You test it in isolation: `curl` the endpoints, see the DB rows, confirm `/health`.

**Integration phase (after several are standalone):**
- Replace stubs with real HTTP calls / real event publish+consume.
- Add the gateway route.
- Test the path across services.

> **Alternative considered:** a *modular monolith* (one process, modules inside) is faster to build but defeats the learning goal (you never feel the distributed-systems pain). We keep true microservices but use standalone-first to get the speed benefit without losing the learning.

---

## 3. THE PER-SERVICE BUILD LOOP (repeat for each service)

This is the repeatable process. The agent builds; **you decide and check** at the marked steps.

```
1. [YOU]    Paste the service's PRD section → define the contract
            (endpoints, entity columns, events in/out).
2. [AGENT]  Scaffold: entity, controller, service, /health route, .env.example,
            Dockerfile. NO migration (you write those).
3. [YOU]    Write the migration BY HAND. Review the entity. Approve the schema.
4. [AGENT]  Implement business logic + 1-2 happy-path tests. Comments explain WHY.
5. [YOU]    Run standalone (infra up + this service). curl the endpoints.
            Confirm /health green and the happy path works.
6. [AGENT]  Add integration: outbox publish / event consume / gateway route.
7. [YOU]    Test the integrated path. Log 4 lines in DAILY_LOG.md. Commit + branch.
```

**Definition of Done (per service):**
- [ ] Runs alone with infra only
- [ ] `GET /health` → `{ status: 'ok', service: '<name>' }`
- [ ] Happy path verified via curl
- [ ] At least one passing test
- [ ] `.env.example` complete, no hardcoded secrets
- [ ] Migration written by hand and reviewed
- [ ] Committed on its own branch, merged after review

---

## 4. BUILD ORDER & PHASES (the roadmap)

### PHASE A — Foundation
**Goal: infra runs, shared code exists.**
- `docker-compose.infra.yml`: postgres, redis, rabbitmq, minio, jaeger, prometheus, grafana — all with healthchecks.
- `libs/`: `types/`, `logger/` (Winston + correlationId via AsyncLocalStorage), `rabbitmq/` (client+publisher+consumer), `rbac/` (requireRole + Role enum), `audit/` (auditLog middleware).
- pnpm workspace, `tsconfig.base.json`, `.eslintrc.js`.
- ✅ Done when: `docker compose -f docker-compose.infra.yml up` is healthy and a "hello" service can import a lib.

### PHASE B — Standalone services (the bulk of the work)
Build **in this order**, each fully standalone (Section 3 loop):

| Order | Service | Teaches | Stub these for now |
|-------|---------|---------|--------------------|
| 1 | **auth-service** | JWT pair, refresh rotation, OAuth, RBAC, bcrypt | — |
| 2 | **api-gateway** | JWT verify, proxy, rate limit, correlation-id | downstream services |
| 3 | **book-catalog-service** | TypeORM, MinIO, Redis cache+SCAN invalidation, soft delete | embeddings (return zeros) |
| 4 | **order-service** | state machine, idempotency key, **Transactional Outbox** | discount call → return 0% |
| 5 | **subscription-service** | Stripe Checkout, plan limits, discount rules | — |
| 6 | **payment-service** | idempotent webhook (raw body!), stripe_event_id unique | — |

> Services 1–6 are the **must-ship core**. Stop here and you have a real system.

### PHASE C — Integration (wire the mesh)
- Set up **RabbitMQ topology** (exchange, DLX, queues, bindings — see PRD §8).
- Build the **outbox worker** (poll every 2s, publish unpublished events, mark published).
- Connect order→subscription discount (real HTTP), payment→subscription (event).
- Gateway routes all `/api/v1/*` to real services.
- ✅ Done when: place order → outbox publishes `order.placed` → it lands in a queue.

### PHASE D — Notification + AI + real-time (the demo)
| Order | Service | Teaches |
|-------|---------|---------|
| 7 | **notification-service** | RabbitMQ consumer, DLQ, exponential backoff, idempotent send |
| 8 | **ai-agent-service** (Python) | OCR, embeddings, **MCP tools**, Claude API, AI safety layer, cost tracking |
| 9 | **chat-service** | Socket.io rooms, Redis adapter, intent classifier, AI bridge |

- ✅ Done when: chat "order me a sci-fi book under $20" → confirm → agent calls MCP tools → order placed → in-app notification arrives via Socket.io.

### PHASE E — Polish
- Frontend (5 pages, shadcn/ui), Faker seed, k6 load test.
- OpenTelemetry in all services → Jaeger trace across 6 services by correlation-id.
- Grafana dashboard (~10 panels). K8s manifests. GitHub Actions CI/CD.

---

## 5. THE ADVANCED PATTERNS — WHERE EACH ONE LIVES

| Pattern | Built in phase | Lives in |
|---------|---------------|----------|
| Transactional Outbox | C | order, subscription, payment (`outbox.worker.ts`) |
| Correlation IDs | A + C | gateway middleware → libs/logger → RabbitMQ headers |
| RBAC | B (auth) | libs/rbac + gateway routes |
| Hybrid search (RRF) | B (catalog) + D (embeddings) | catalog `search.service.ts` |
| AI safety layer | D | ai-agent `safety_layer.py` |
| AI cost tracking | D | ai-agent `cost_tracker.py` + `ai_usage` table |
| Soft deletes | B (each entity) | `@DeleteDateColumn()` |
| Audit logging | B (auth onward) | libs/audit middleware |

---

## 6. KEY DECISIONS & TRADE-OFFS (interview answers)

- **Database-per-service:** services never touch another's DB. They get foreign data via HTTP (sync) or events (async). Trade-off: no cross-service JOINs, eventual consistency — that's the point.
- **Outbox over direct publish:** DB write + event are one transaction. RabbitMQ can be down; events are never lost. Trade-off: ~2s publish latency (poll interval).
- **JWT verified only at gateway:** downstream services trust `X-User-Id`. Trade-off: services aren't independently secure — fine inside a private network, not on the public internet.
- **Idempotency keys:** client retries (network drop) don't create duplicate orders. Same for Stripe webhooks via `stripe_event_id UNIQUE`.
- **Hybrid search:** pgvector (meaning) + tsvector (keywords) fused by Reciprocal Rank Fusion. Either alone misses cases the other catches.

---

## 7. AI / CLAUDE NOTES (keep current)

- **Model:** use **`claude-sonnet-4-6`** (current Sonnet). The PRD's `claude-sonnet-4-20250514` is outdated — replace it everywhere in `ai-agent-service`.
- **Prompt caching:** mark the system prompt (tool defs + business rules) `cache_control: {type: 'ephemeral'}` — cache reads bill far cheaper. Track `cache_read_input_tokens` in `ai_usage`.
- **Pricing:** verify current Sonnet input/output rates before hardcoding them in `cost_tracker.py` — don't copy stale numbers from the PRD.
- **MCP tools = real actions.** Always run the safety layer (injection check → purchase confirmation → role authorization) before executing `place_order`.

---

## 8. RISKS & MITIGATIONS

| Risk | Mitigation |
|------|------------|
| Scope too big for the time | Ship core 1–6 first; 7–9 are stretch. |
| Agent builds breadth, nothing runs | Enforce "standalone + /health + curl" before moving on. |
| Integration debugging hell | Wire services in *pairs*, test each link before adding the next. |
| Migrations drift from entities | You write migrations by hand; review every schema change. |
| RabbitMQ/outbox bugs hide | Test outbox with RabbitMQ deliberately stopped — events must survive. |
| Stale Claude model/pricing | Pin `claude-sonnet-4-6`; verify pricing at build time. |

---

## 9. QUICK START CHECKLIST

```
[ ] Phase A: infra up + healthy, libs scaffolded
[ ] auth-service standalone done
[ ] api-gateway standalone done (downstream stubbed)
[ ] book-catalog-service standalone done
[ ] order-service standalone done (outbox table + entity)
[ ] subscription + payment standalone done
[ ] Phase C: RabbitMQ topology + outbox worker + first event flows
[ ] notification-service consuming events with DLQ
[ ] ai-agent-service: MCP tools + safety + cost tracking
[ ] chat-service: Socket.io + agent bridge → AUTONOMOUS ORDER DEMO WORKS
[ ] frontend, observability, K8s, CI/CD
```

---

*Pair this with `PAGEVAULT_PRD_FINAL_V2`. Update `DAILY_LOG.md` after every session. Build standalone, integrate deliberately, ship the core.*
