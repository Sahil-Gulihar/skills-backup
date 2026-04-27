# Store Analytics Dashboard — Implementation Plan

## Context

Greenfield project at `/Users/sahilgulihar/Developer/amboras` (currently empty). The goal is to build a real-time analytics dashboard for store owners who need revenue, conversion, and product insights from a high-volume event stream (~10,000 events/min across all stores). The system must load in <2 seconds and the overview API must respond in <500ms even with millions of events.

---

## Repository Structure

Simple two-app structure — no monorepo tooling needed.

```
amboras/
├── backend/                      # NestJS app (port 3001)
├── frontend/                     # Next.js 14 app (port 3000)
├── .env.example                  # all env vars documented
└── README.md                     # setup, architecture overview, API docs
```

### README.md Contents
- Project overview and architecture diagram
- Prerequisites (Node, Docker)
- Local dev setup (docker compose up, install, migrate, start)
- Environment variables reference
- API endpoint documentation (all routes, request/response shapes)
- Deployment notes

### .env.example
```bash
# Backend
DATABASE_URL=postgresql://amboras:password@localhost:5432/amboras_db
REDIS_URL=redis://localhost:6379
JWT_SECRET=change-me-256-bit-random
JWT_REFRESH_SECRET=change-me-256-bit-random
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
APP_PORT=3001

# Frontend
NEXT_PUBLIC_API_URL=http://localhost:3001
```

The backend contains a `docker-compose.yml` (or at root) for Postgres + Redis local dev.

---

## Database Schema (PostgreSQL)

### Key Design Decisions

1. **Partitioned `events` table** — RANGE partitioned by `timestamp` (monthly). Partition pruning eliminates full-table scans for date-ranged queries at scale.
2. **Pre-aggregation tables** — `analytics_hourly` and `top_products_hourly` are populated by scheduled jobs. The overview endpoint queries these (~720 rows for 30-day window) not raw events.
3. **Hot-path columns promoted** — `product_id`, `amount`, `currency`, `session_id` are real indexed columns; `raw_data JSONB` stores the full payload for forward compatibility.

```sql
-- events (partitioned by timestamp monthly)
CREATE TABLE events (
    event_id    TEXT, store_id UUID, event_type event_type,
    timestamp   TIMESTAMPTZ, product_id TEXT, amount NUMERIC(12,4),
    currency    TEXT, session_id TEXT, raw_data JSONB,
    inserted_at TIMESTAMPTZ DEFAULT NOW()
) PARTITION BY RANGE (timestamp);

CREATE INDEX idx_events_store_time      ON events (store_id, timestamp DESC);
CREATE INDEX idx_events_store_type_time ON events (store_id, event_type, timestamp DESC);
CREATE INDEX idx_events_recent          ON events (store_id, inserted_at DESC)
    INCLUDE (event_id, event_type, amount, product_id);

-- pre-aggregation (what /overview and /top-products query)
CREATE TABLE analytics_hourly (
    store_id UUID, hour_bucket TIMESTAMPTZ, event_type event_type,
    event_count BIGINT, revenue NUMERIC(14,4), unique_sessions BIGINT,
    UNIQUE (store_id, hour_bucket, event_type)
);

CREATE TABLE top_products_hourly (
    store_id UUID, hour_bucket TIMESTAMPTZ, product_id TEXT,
    revenue NUMERIC(14,4), unit_count BIGINT,
    UNIQUE (store_id, hour_bucket, product_id)
);

-- live visitors (ephemeral, backed by Redis primarily)
CREATE TABLE visitor_sessions (
    session_id TEXT, store_id UUID, last_seen TIMESTAMPTZ, page_path TEXT,
    PRIMARY KEY (session_id, store_id)
);
```

---

## NestJS Module Breakdown (`backend/src/`)

```
auth/           → POST /auth/login, POST /auth/refresh; JWT strategy; StoreOwnershipGuard
stores/         → store entity + service (used by auth)
events/         → POST /api/v1/events  (ingestion, busts recent-activity cache, triggers SSE)
analytics/
  ├── analytics.controller.ts   → GET /api/v1/analytics/overview|top-products|recent-activity
  ├── analytics.service.ts      → orchestrates cache + DB
  ├── analytics.repository.ts   → SQL against analytics_hourly + top_products_hourly
  └── aggregation/
      ├── aggregation.service.ts    → UPSERT logic for pre-agg tables
      └── aggregation.scheduler.ts  → @Cron every 5 min (current hour) + hourly (complete hour)
realtime/       → GET /api/v1/realtime/stream  (SSE); SseService (per-store RxJS Subject map)
cache/          → typed Redis wrapper (CacheService), key schema, TTL constants
```

### Multi-Tenancy

- `JwtStrategy` extracts `{ sub, store_id, role }` from token.
- `StoreOwnershipGuard` compares `req.user.store_id` against any `store_id` query param → 403 on mismatch.
- All repository methods require `storeId: string` as first param — never derived from request body.

---

## Caching Architecture (Redis)

Cache-aside pattern. Redis key schema:

```
analytics:overview:{store_id}:today          TTL: 60s
analytics:overview:{store_id}:week           TTL: 300s
analytics:overview:{store_id}:month          TTL: 900s
analytics:top-products:{store_id}:today      TTL: 120s
analytics:recent:{store_id}                  TTL: 10s
realtime:visitors:{store_id}                 sorted set (score = unix timestamp)
```

Aggregation scheduler **writes through** to Redis after each upsert (today bucket). Ingestion endpoint calls `CacheService.del(recentActivityKey)` immediately.

---

## Real-Time Architecture (SSE)

**Why SSE over WebSocket**: data flows strictly server→client; works over HTTP/1.1; no sticky sessions needed; browser auto-reconnects; NestJS `@Sse()` + browser `EventSource` are first-class.

**Flow**:
```
POST /api/v1/events
  → persist to DB
  → SseService.broadcast(storeId, event)   // RxJS Subject.next()
  → all connected EventSource clients for that storeId receive message < 100ms

GET /api/v1/realtime/stream
  → validate JWT
  → return Observable<MessageEvent> from per-store Subject
```

**Live visitors**: Redis ZADD on every `page_view` (score = now unix), ZREMRANGEBYSCORE to evict > 5min old, ZCARD → count → broadcast `{ type: 'visitor_count', count }` via SSE.

---

## Next.js Frontend (`frontend/src/`)

```
app/
  (auth)/login/page.tsx           → login form
  dashboard/page.tsx              → main dashboard (Server Component shell)
components/dashboard/
  MetricsGrid.tsx                 → 4 KPI cards (revenue today/week/month, conversion rate)
  RevenueChart.tsx                → hourly/daily area chart (Recharts)
  ConversionFunnel.tsx            → page_view → purchase funnel
  TopProductsTable.tsx            → top 10 by revenue
  RecentActivity.tsx              → live-updating last 20 events
  LiveVisitorsBadge.tsx           → pulsing dot + count in header
  DateRangePicker.tsx             → URL-synced date range
hooks/
  useAnalyticsOverview.ts         → React Query, staleTime: 30s
  useTopProducts.ts               → React Query, staleTime: 60s
  useRecentActivity.ts            → React Query, staleTime: 10s
  useRealtimeStream.ts            → EventSource hook; on 'metric_update' → invalidateQueries
  useDateRange.ts                 → reads/writes URL search params
lib/
  api-client.ts                   → typed fetch wrapper, auto-injects auth header, 401 → refresh
```

**Responsive**: Tailwind grid `grid-cols-1 sm:grid-cols-2 lg:grid-cols-4`. Sidebar collapses to drawer on mobile. Each section has independent skeleton/error states.

---

## Key Dependencies

**Backend**: `@nestjs/jwt`, `@nestjs/passport`, `@nestjs/schedule`, `typeorm`, `pg`, `ioredis`, `class-validator`, `bcryptjs`, `helmet`, `rxjs`

**Frontend**: `next@14`, `@tanstack/react-query`, `recharts`, `tailwindcss`, `shadcn/ui`, `react-day-picker`, `date-fns`, `zod`

---

## Implementation Phases

| Phase | Goal | Key Deliverables |
|-------|------|-----------------|
| 1 | Foundation | pnpm workspace, docker-compose, DB migrations, auth working |
| 2 | Analytics APIs | All 3 GET endpoints, aggregation cron, Redis caching, multi-tenancy guard |
| 3 | Real-Time | SSE stream, live visitors counter, broadcast on ingestion |
| 4 | Dashboard UI | All components, data hooks, date range, SSE integration |
| 5 | Polish | Index verification (EXPLAIN ANALYZE), rate limiting, partition automation, CSP |
| 6 | Testing | Unit + integration (NestJS), component tests (RTL), E2E (Playwright) |

---

## Performance Guarantees

| Endpoint | Cold path | Hot path (Redis) |
|----------|-----------|-----------------|
| `/overview` | < 80ms (analytics_hourly query) | < 10ms |
| `/top-products` | < 60ms | < 10ms |
| `/recent-activity` | < 30ms (covered index, LIMIT 20) | < 10ms |
| SSE broadcast latency | < 100ms after ingestion | — |

---

## Critical Files

- `infra/migrations/001_initial_schema.sql` — partitioning + index choices set here are hard to change later
- `backend/src/analytics/analytics.repository.ts` — most performance-critical queries
- `backend/src/analytics/aggregation/aggregation.service.ts` — correctness = dashboard accuracy
- `backend/src/auth/guards/store-ownership.guard.ts` — multi-tenancy isolation; a bug here leaks cross-tenant data
- `frontend/src/hooks/useRealtimeStream.ts` — bridges SSE stream to React Query cache invalidation

---

## Verification

```bash
# Start infra
docker compose up -d

# Run migrations
cd backend && npm run migration:run

# Start servers (two terminals)
cd backend && npm run start:dev   # :3001
cd frontend && npm run dev        # :3000

# Smoke test
curl -X POST http://localhost:3001/auth/login -d '{"email":"owner@test.com","password":"..."}'
curl -H "Authorization: Bearer <token>" http://localhost:3001/api/v1/analytics/overview
# → response time < 500ms, correct store data, 403 on wrong store_id

# SSE test
curl -N -H "Authorization: Bearer <token>" http://localhost:3001/api/v1/realtime/stream
# In another terminal, POST an event → verify it appears in SSE stream within 200ms
```
