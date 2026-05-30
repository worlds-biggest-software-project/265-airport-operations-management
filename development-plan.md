# Airport Operations Management — Phased Development Plan

> Project: 265-airport-operations-management · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the four `data-model-suggestion-*.md` files into a concrete, phased build. The database design is grounded in **Data Model Suggestion 1 (Entity-Centric Normalized Relational)** as the source of truth, augmented with the **immutable audit log** strength of Suggestion 2 and a lightweight **`graph_edges` impact-analysis layer** from Suggestion 4 to power AI cascade prediction. Suggestion 3's JSONB-extension idea is adopted selectively (a `details JSONB` column on operational tables) to absorb jurisdiction-specific fields without migrations.

The product is an AI-native, open-source **Airport Operations Management Platform (AODB + AOMS)** for regional airports, ground handlers, and airline operations control centres — a SaaS-first, optionally self-hosted alternative to Amadeus AODB, SITA AirportConnect, INFORM GroundStar, and ADB SAFEGATE.

---

## Core Requirements (synthesised)

1. **What it does** — Maintains an Airport Operational Database (AODB) of flight schedules and live operational data, manages gates/stands/resources with constraint-based and AI-assisted assignment, coordinates ground handling and turnarounds, surfaces passenger-flow/queue data, and shares operational state across stakeholders via A-CDM milestones and standards-compliant APIs.
2. **Who uses it** — Airport operations directors and duty managers (hubs/regional), IT/digital-transformation leads at regional airports, ground-handling dispatchers, and airline operations control centres (OCC) consuming A-CDM feeds.
3. **Differentiators** — AI-native gate-conflict prediction and auto-resolution, AI turnaround at-risk monitoring, natural-language operations briefings, predictive crew-demand modelling, and sustainability (carbon/noise) overlays — none standardised across incumbents.
4. **MVP scope** (features.md "Must-have") — AODB with flight schedule integration; gate and stand management; ground handling coordination; passenger flow visibility; reporting and analytics; airline-system integration.
5. **v1.1 scope** (features.md "Should-have") — Constraint-based optimisation, predictive delay management, real-time passenger analytics, A-CDM, resource allocation optimisation, multi-stakeholder coordination.
6. **Backlog** (features.md "Nice-to-have") — A-VDGS/airside hardware, predictive maintenance, advanced demand forecasting, autonomous decision support, sustainability tracking, real-time simulation.
7. **Deployment** — SaaS-first multi-tenant (row-level `tenant_id`), with a self-hosted Docker Compose option.
8. **Integration surface** — Inbound: IATA SSIM flat files, IATA AIDX XML, A-CDM milestone feeds. External data: SITA developer.aero, FlightAware AeroAPI, OAG, OpenSky (prototyping). Outbound: ACRIS-compatible REST (Passenger Wait Times, Seamless Travel), FIDS, webhooks, NL briefings.
9. **Standards** — SSIM (SCR/SHL/MVT/SSM), AIDX XML, A-CDM (EUROCONTROL), ACRIS (OpenAPI 3.0.1), AIXM 5.1 (aerodrome geometry), ICAO Annex 14 (stand clearance), OAuth 2.0 + JWT (RFC 6749/7519/9068), OpenAPI 3.1, OWASP API Security Top 10, NIST SP 800-53, GDPR, ISO 8601.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | **Python 3.12** | The differentiators are AI/ML-heavy (delay prediction, crew forecasting, NL briefings, conflict scoring). Python has the strongest ecosystem for OR-Tools optimisation, scikit-learn/XGBoost, and LLM SDKs, and excellent XML/flat-file parsing for AIDX/SSIM. |
| API framework | **FastAPI** | Async-native (needed for high-throughput webhook/feed ingestion), generates **OpenAPI 3.1** automatically — required to publish ACRIS-compatible specs — and integrates cleanly with Pydantic v2 for AIDX/SSIM model validation. |
| Data validation | **Pydantic v2** | Single source of truth for request/response and message-parsing models; enforces SSIM field widths and AIDX element constraints at the type level. |
| Database | **PostgreSQL 16** | Suggestion 1 assumes Postgres (RLS multi-tenancy, JSONB, array columns, `tstzrange` exclusion constraints for stand-occupancy conflicts). PostGIS extension covers AIXM 5.1 aerodrome geometry. |
| Spatial | **PostGIS 3.4** | Stand/gate geometry, clearance polygons, AIXM-aligned spatial queries (Annex 14). |
| ORM / migrations | **SQLAlchemy 2.0 + Alembic** | Mature async support; Alembic gives reviewable, versioned migrations across the ~40-table schema. |
| Task queue | **Celery + Redis** | Async workloads: feed ingestion, AIDX webhook processing, optimisation runs, ML inference, NL-briefing generation, notification fan-out. Redis doubles as cache and Celery broker/result backend. |
| Real-time push | **WebSockets (FastAPI) + Redis Pub/Sub** | Dashboards refresh every 5–15s; Redis Pub/Sub fans operational changes out to connected dashboard/FIDS clients without DB polling. |
| Optimisation engine | **Google OR-Tools (CP-SAT)** | Gate/stand assignment is a constraint-satisfaction + optimisation problem (Annex 14 clearance, adjacency blocks, towing, preferences). CP-SAT is the proven open-source solver for this class. |
| ML | **scikit-learn + XGBoost** | Tabular delay/turnaround-risk/crew-demand prediction. Gradient-boosted trees outperform deep nets on this tabular, modest-volume data and are explainable for ops users. |
| LLM provider | **Pluggable via LiteLLM** (default: Anthropic Claude) | NL briefings, delay-report generation, handover summaries. LiteLLM abstracts the provider so self-hosted deployments can point at a local model. |
| Frontend | **Next.js 16 (App Router) + React + TypeScript** | Operational dashboards (live flight board, gate/stand Gantt, turnaround monitor) need rich interactivity and server components for fast initial loads. shadcn/ui + Tailwind for the component layer. |
| Charts / Gantt | **visx + a custom resource-timeline component** | Gate/stand/resource allocation is a horizontal-timeline (Gantt) UI; visx gives low-level control for dense operational timelines. |
| Auth | **OAuth 2.0 + JWT (Authlib), RS256** | standards.md mandates OAuth 2.0 client-credentials for system-to-system (SITA/Amadeus/OAG parity) and RFC 9068 JWT access tokens. Human users via OIDC (Keycloak-compatible). |
| AuthZ | **RBAC with scoped roles** | `roles.permissions TEXT[]` + airport-scoped `user_roles` per Suggestion 1; enforced in a FastAPI dependency. |
| XML handling | **lxml** | AIDX (v22.1) and AIXM 5.1 are large XML schemas; lxml gives XSD validation and fast parsing. |
| Containerisation | **Docker + Docker Compose** | Self-hosted deployment posture; Compose bundles app, Postgres+PostGIS, Redis, Celery worker/beat. |
| Testing | **pytest + pytest-asyncio + httpx** | Standard async test stack; `testcontainers` for real-Postgres integration tests. |
| Frontend testing | **Vitest + Playwright** | Unit/component and E2E dashboard flows. |
| Code quality | **ruff (lint+format), mypy (types); eslint + prettier (FE)** | Single fast toolchain for Python; standard FE toolchain. |
| Package mgmt | **uv (Python), pnpm (frontend)** | uv for fast, reproducible Python installs; pnpm for the Next.js app. |
| CI | **GitHub Actions** | Lint, type-check, test matrix, Docker build, OpenAPI spec diff. |

### Project Structure

```
airport-operations-management/
├── pyproject.toml
├── uv.lock
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── alembic.ini
├── README.md
├── openapi/                         # exported OpenAPI 3.1 specs (ACRIS-compatible)
│   └── acris-passenger-wait-times.yaml
├── migrations/                      # Alembic migrations
│   └── versions/
├── src/
│   └── aoms/
│       ├── __init__.py
│       ├── main.py                  # FastAPI app factory
│       ├── config.py                # Pydantic Settings (env-driven)
│       ├── db.py                    # async engine, session, RLS helpers
│       ├── deps.py                  # auth/tenant/RBAC dependencies
│       ├── models/                  # SQLAlchemy ORM models (by domain)
│       │   ├── reference.py         # tenants, airports, airlines, aircraft_types
│       │   ├── aerodrome.py         # terminals, runways, aprons, stands, gates, constraints
│       │   ├── flights.py           # flights, flight_times, disruptions, seasons
│       │   ├── acdm.py              # acdm_milestones
│       │   ├── resources.py         # resources, allocations, desks, belts
│       │   ├── ground.py            # handlers, contracts, turnarounds, tasks
│       │   ├── crew.py              # crew_members, teams, shifts
│       │   ├── pax.py               # checkpoints, queues, devices, measurements
│       │   ├── rbac.py             # users, roles, user_roles
│       │   ├── audit.py             # audit_log, graph_edges
│       │   └── notify.py            # notification_rules, fids_displays
│       ├── schemas/                 # Pydantic request/response + message models
│       ├── api/                     # FastAPI routers (versioned under /api/v1)
│       │   ├── flights.py
│       │   ├── aerodrome.py
│       │   ├── assignment.py
│       │   ├── turnaround.py
│       │   ├── pax.py
│       │   ├── resources.py
│       │   ├── reports.py
│       │   ├── acris.py            # ACRIS-compatible public endpoints
│       │   ├── ws.py               # WebSocket live-feed
│       │   └── ai.py               # briefings, predictions, conflict resolution
│       ├── services/                # business logic (framework-agnostic)
│       │   ├── aodb.py
│       │   ├── assignment.py        # OR-Tools gate/stand engine
│       │   ├── turnaround.py
│       │   ├── conflict.py          # graph-edge impact analysis
│       │   ├── audit.py
│       │   └── events.py            # Redis pub/sub change broadcaster
│       ├── integrations/            # external feeds & message formats
│       │   ├── ssim/                # SSIM flat-file parser/writer
│       │   ├── aidx/                # AIDX XML parser/serialiser
│       │   ├── acdm/                # A-CDM milestone ingestion
│       │   ├── providers/           # SITA, AeroAPI, OAG, OpenSky clients
│       │   └── fids.py
│       ├── ml/                      # models, feature pipelines, training
│       │   ├── delay.py
│       │   ├── turnaround_risk.py
│       │   ├── crew_demand.py
│       │   └── features.py
│       ├── llm/                     # NL briefing/report generation
│       │   ├── client.py            # LiteLLM wrapper
│       │   └── prompts.py
│       ├── tasks/                   # Celery tasks
│       │   ├── ingest.py
│       │   ├── optimize.py
│       │   ├── predict.py
│       │   └── notify.py
│       └── security/                # OAuth/JWT, RBAC, GDPR data-minimisation
├── tests/
│   ├── conftest.py                  # fixtures: testcontainers Postgres, app client
│   ├── fixtures/                    # sample SSIM/AIDX files, seed data
│   ├── unit/
│   ├── integration/
│   └── e2e/
└── frontend/
    ├── package.json
    ├── app/                         # Next.js App Router pages
    │   ├── (dashboard)/
    │   │   ├── flights/
    │   │   ├── gates/
    │   │   ├── turnarounds/
    │   │   └── pax/
    │   └── api/                     # BFF route handlers
    ├── components/                  # shadcn/ui + visx timelines
    ├── lib/                         # API client, WS client, auth
    └── tests/
```

The structure groups by **concern** (models, services, integrations, api, ml, llm), so every phase below adds files without restructuring.

---

## Phase 1: Foundation, Schema & Multi-Tenancy

### Purpose
Establish the runnable skeleton: project scaffolding, configuration, the PostgreSQL+PostGIS schema (reference + aerodrome + RBAC tables), Alembic migrations, multi-tenant row-level security, and the immutable audit log. After this phase the app boots, connects to the database, enforces tenant isolation, and exposes health/auth endpoints — the platform on which all operational data sits.

### Tasks

#### 1.1 — Project scaffolding & config
**What**: Initialise the Python package, dependency management, Docker Compose stack, and environment-driven configuration.

**Design**:
- `pyproject.toml` with dependencies pinned (fastapi, uvicorn, sqlalchemy[asyncio], asyncpg, alembic, pydantic, pydantic-settings, redis, celery, authlib, lxml, ortools, scikit-learn, xgboost, litellm, geoalchemy2).
- `docker-compose.yml` services: `api`, `worker` (Celery), `beat`, `db` (`postgis/postgis:16-3.4`), `redis`.
- `config.py`:
```python
class Settings(BaseSettings):
    database_url: str
    redis_url: str = "redis://redis:6379/0"
    jwt_public_key_path: str
    jwt_issuer: str = "aoms"
    jwt_audience: str = "aoms-api"
    llm_provider: str = "anthropic"
    llm_model: str = "claude-sonnet-4-5"
    default_tenant_id: UUID | None = None
    cors_origins: list[str] = []
    model_config = SettingsConfigDict(env_prefix="AOMS_", env_file=".env")
```
- `main.py` exposes `GET /health` returning `{"status": "ok", "db": <bool>, "redis": <bool>}`.

**Testing**:
- `Unit: Settings loads from env vars with AOMS_ prefix → correct typed values`
- `Unit: missing required DATABASE_URL → ValidationError naming database_url`
- `Integration: GET /health with db+redis up → 200 {"status":"ok","db":true,"redis":true}`
- `Integration: GET /health with db down → 503, db:false`

#### 1.2 — Reference, aerodrome & RBAC schema + migrations
**What**: Implement SQLAlchemy models and the initial Alembic migration for reference data, aerodrome infrastructure, and RBAC, per Suggestion 1.

**Design**:
- Tables (Suggestion 1 DDL): `tenants`, `airports`, `terminals`, `airlines`, `aircraft_types`, `runways`, `aprons`, `stands`, `gates`, `stand_constraints`, `users`, `roles`, `user_roles`.
- Add a `details JSONB DEFAULT '{}'` column to `stands`, `gates`, `airports` (Suggestion 3 extension hook for jurisdiction-specific fields).
- Spatial: `stands.geom GEOMETRY(Polygon, 4326)`, `gates.geom GEOMETRY(Point, 4326)` via GeoAlchemy2 (AIXM 5.1 alignment).
- Every operational/reference table carries `tenant_id UUID NOT NULL` (except global reference `airlines`, `aircraft_types`).
- Enable required extensions in migration: `CREATE EXTENSION IF NOT EXISTS postgis; CREATE EXTENSION IF NOT EXISTS "uuid-ossp";`

**Testing**:
- `Integration (testcontainers): run alembic upgrade head → all tables exist, PostGIS enabled`
- `Integration: insert stand with max_icao_cat='F', polygon geom → row persists, ST_Area computable`
- `Integration: duplicate (airport_id, code) on stands → IntegrityError`
- `Integration: stand_constraints CHECK stand_id != blocked_stand_id → rejects self-block`
- `Migration round-trip: alembic downgrade base then upgrade head → no drift`

#### 1.3 — Row-level multi-tenancy
**What**: Enforce tenant isolation via PostgreSQL RLS plus a session-level tenant context.

**Design**:
- For each tenant-scoped table: `ALTER TABLE … ENABLE ROW LEVEL SECURITY;` and policy `USING (tenant_id = current_setting('app.tenant_id')::uuid)`.
- `db.py` `tenant_session(tenant_id)` async context manager issues `SET LOCAL app.tenant_id = :tid` per transaction.
- `deps.py` `get_tenant_session` dependency resolves tenant from the JWT `tenant` claim.

**Testing**:
- `Integration: query flights as tenant A → only tenant A rows returned`
- `Integration: attempt to read tenant B row in tenant A session → 0 rows`
- `Integration: insert with mismatched tenant_id under RLS → policy violation`

#### 1.4 — OAuth 2.0 / JWT auth & RBAC
**What**: System-to-system OAuth 2.0 client-credentials + human OIDC login, JWT (RS256, RFC 9068) verification, and RBAC enforcement.

**Design**:
- `security/jwt.py` verifies RS256 tokens against `jwt_public_key_path`, validates `iss`/`aud`/`exp`, extracts `sub`, `tenant`, `scope`/`permissions`.
- `deps.py`:
```python
def require(*perms: str) -> Callable:
    async def dep(claims: Claims = Depends(current_claims)):
        if not set(perms) <= set(claims.permissions):
            raise HTTPException(403, "insufficient_scope")
        return claims
    return dep
```
- Permission strings per Suggestion 1: `flights:read`, `flights:write`, `gates:assign`, `reports:view`, `pax:read`, etc.
- OWASP API Security alignment: object-level authZ enforced by RLS + explicit tenant check; rate limiting middleware (Redis token bucket).

**Testing**:
- `Unit: valid RS256 token → Claims with permissions parsed`
- `Unit: expired token → 401 token_expired`
- `Unit: wrong audience → 401`
- `Integration: endpoint guarded by require("gates:assign") with token lacking scope → 403`
- `Integration: rate limit exceeded → 429 with Retry-After header`

#### 1.5 — Immutable audit log
**What**: Append-only audit trail capturing before/after state for every operational write (Suggestion 2 audit strength, NIST SP 800-53 audit controls).

**Design**:
- `audit_log` table from Suggestion 1 (`action`, `entity_type`, `entity_id`, `old_values JSONB`, `new_values JSONB`, `user_id`, `ip_address`, `created_at`).
- SQLAlchemy event listeners (`after_insert`/`after_update`/`after_delete`) on operational models write audit rows in the same transaction.
- Audit rows are insert-only; a DB trigger raises on UPDATE/DELETE of `audit_log`.

**Testing**:
- `Integration: update flight gate → audit_log row with old/new gate_id and action 'flight.update'`
- `Integration: attempt UPDATE on audit_log → trigger raises`
- `Integration: audit row carries user_id and tenant_id from session context`

---

## Phase 2: AODB Core — Flights & Schedules

### Purpose
Build the heart of the platform: the flight data model and CRUD/query services with operational time tracking and disruptions. After this phase the system is a working AODB — flights can be created, scheduled, updated, queried by airport/date/status, and their full time/disruption history retained.

### Tasks

#### 2.1 — Flight & schedule models
**What**: Implement `flights`, `flight_times`, `flight_disruptions`, `schedule_seasons` per Suggestion 1.

**Design**:
- `Flight` ORM with all Suggestion-1 fields (identification, direction, routing, aircraft, schedule, estimated/actual times, terminal/stand/gate FKs, status enum, linked_flight, pax/bag/cargo counts, `details JSONB`).
- Status state machine: `scheduled → on_time | delayed → boarding → departed → airborne → landed → arrived`; plus `cancelled`, `diverted` reachable from most states. Transitions validated in `services/aodb.py`.
- `flight_times.time_type` validated against AIDX set (`SIBT,SOBT,EIBT,EOBT,AIBT,AOBT,ATOT,ALDT,STA,STD,ETA,ETD,ATA,ATD`).
- `flight_disruptions.delay_code` validated against IATA two-char delay-code groups 0–9.

**Testing**:
- `Unit: transition scheduled→boarding allowed; landed→scheduled rejected with InvalidTransition`
- `Unit: invalid AIDX time_type 'XXXX' → ValidationError`
- `Unit: invalid IATA delay_code 'ZZ' → ValidationError`
- `Integration: insert arrival flight, add ATA flight_time → retrievable in time history`

#### 2.2 — Flight CRUD & query API
**What**: REST endpoints to create, update, and query flights.

**Design**:
- `POST /api/v1/flights` (require `flights:write`) → 201 with flight id.
- `PATCH /api/v1/flights/{id}` → partial update; status changes validated by the state machine.
- `GET /api/v1/flights?airport=LHR&date=2026-06-15&direction=D&status=delayed&page=…` → paginated.
- `GET /api/v1/flights/{id}` → full flight incl. times, disruptions, milestones.
- Response schemas in Pydantic; times serialised ISO 8601 UTC.

**Testing**:
- `Integration: POST valid flight → 201, GET by id returns it`
- `Integration: GET filtered by airport+date → only matching flights`
- `Integration: PATCH status scheduled→cancelled → 200, disruption auto-created`
- `Integration: POST without flights:write scope → 403`
- `Integration: GET with invalid date format → 422`

#### 2.3 — Linked-flight (turnaround pairing) logic
**What**: Pair inbound/outbound legs of the same aircraft to support turnaround tracking.

**Design**:
- `services/aodb.link_flights(arrival_id, departure_id)` sets reciprocal `linked_flight_id`, validating same `aircraft_registration` and feasible ground time.
- Auto-pairing heuristic on flight insert: match by registration + same airport + departure STD within [arrival STA, STA + max_ground_minutes].

**Testing**:
- `Unit: link two flights, different registration → ValueError`
- `Unit: auto-pair finds candidate within ground-time window → linked`
- `Integration: linked flights expose each other via GET`

---

## Phase 3: SSIM & AIDX Integration

### Purpose
Connect the AODB to the real aviation data ecosystem by ingesting IATA SSIM schedule files and AIDX operational XML messages, and by emitting them. After this phase the platform can load a season schedule from an SSIM file and process live AIDX updates — the table-stakes "integration with airline systems" feature.

### Tasks

#### 3.1 — SSIM flat-file parser/writer
**What**: Parse and generate IATA SSIM (36th Ed.) fixed-width 200-byte flat files (record types 1–5).

**Design**:
- `integrations/ssim/parser.py` reads the five record types; record type 3 (flight leg) mapped to `Flight` + `schedule_seasons` per Suggestion 1's documented SSIM mapping (carrier, flight number, service type, period of operation, frequency days, origin/destination, STA/STD, aircraft type).
- Frequency-day expansion: period-of-operation + day-of-operation pattern (`1234567`) expands into individual dated flights.
- `writer.py` serialises a season back to SSIM for outbound exchange.
- Strict field-width validation (200 bytes/record) with line-number error reporting.

**Testing**:
- `Fixture: parse sample SSIM file → expected N flights with correct STA/STD/aircraft`
- `Unit: record line ≠ 200 bytes → ParseError with line number`
- `Unit: frequency '1010100' over a 2-week period → correct dated occurrences`
- `Round-trip: parse → write → parse yields identical flight set`

#### 3.2 — AIDX XML parser/serialiser
**What**: Parse and emit IATA AIDX (v22.1) operational XML messages.

**Design**:
- `integrations/aidx/parser.py` uses lxml with the AIDX XSD; maps the ~180 elements onto `flights`, `flight_times`, `flight_disruptions`, and A-CDM milestones (Suggestion 1 distribution).
- Idempotent upsert keyed on flight identity (airline+number+date+direction); newer message timestamp wins.
- `serializer.py` emits AIDX for outbound A-CDM/airline notifications.

**Testing**:
- `Fixture: parse AIDX FlightLeg message → flight upserted with operational times`
- `Unit: XSD-invalid AIDX → ValidationError, nothing persisted`
- `Unit: older message after newer → ignored (no overwrite)`
- `Round-trip: parse → serialise → re-parse equals original element set`

#### 3.3 — AIDX webhook & feed ingestion (async)
**What**: Receive AIDX pushes and poll external schedule providers via Celery.

**Design**:
- `POST /api/v1/feeds/aidx` (mTLS or signed) → enqueues `tasks.ingest.process_aidx`; returns 202.
- Signature/cert verification before enqueue (OWASP — reject unauthenticated at the edge).
- `tasks.ingest.poll_provider` (Celery beat) pulls schedules/status from configured provider clients (3.4) on a schedule.

**Testing**:
- `Integration (mocked): POST AIDX with valid signature → 202, task enqueued`
- `Integration (mocked): invalid signature → 401, no task enqueued`
- `Integration: malformed XML payload → task moves to failure queue, flight unchanged`

#### 3.4 — External provider clients
**What**: Pluggable read clients for SITA developer.aero, FlightAware AeroAPI v4, OAG, and OpenSky.

**Design**:
- `integrations/providers/base.py` `FlightDataProvider` protocol: `get_schedule(airport, date)`, `get_status(flight_id)`.
- Concrete clients per standards.md (API-key auth for SITA/AeroAPI/OAG; OAuth2 for Amadeus self-service; anonymous/registered for OpenSky). Responses normalised to internal Pydantic models.
- Config selects active provider(s); `litellm`-style fallback ordering.

**Testing**:
- `Unit (mocked HTTP): AeroAPI response → normalised FlightStatus`
- `Unit: provider 5xx → retry then raise ProviderError`
- `Integration (optional, real key, marked @real): OpenSky anonymous state vectors fetched`

---

## Phase 4: Gate & Stand Management + Conflict Detection

### Purpose
Add the resource that operations teams spend most of their day on: assigning aircraft to stands and passengers to gates, with hard-constraint validation and real-time conflict detection. After this phase users can manually assign/reassign stands and gates and the system blocks invalid assignments and flags overlaps — the foundation the AI optimiser (Phase 7) builds on.

### Tasks

#### 4.1 — Stand/gate assignment service with hard constraints
**What**: Assign/unassign stands and gates with ICAO Annex 14 clearance and adjacency-constraint enforcement.

**Design**:
- `services/assignment.assign_stand(flight_id, stand_id)` validates:
  - `aircraft.wingspan_m <= stand.max_wingspan_m`, `length_m <= max_length_m`, `aircraft.icao_category <= stand.max_icao_cat`.
  - `stand_type` compatible with flight (cargo vs pax).
  - No `stand_constraints` adjacency block triggered by aircraft category/wingspan.
  - No time overlap with another flight's occupancy (turnaround window).
- Time-overlap enforced at DB level via a `tstzrange` GIST **exclusion constraint** on a derived `stand_occupancy` materialised view/table to prevent races.
- Endpoints: `POST /api/v1/flights/{id}/stand`, `POST /api/v1/flights/{id}/gate`, `DELETE` counterparts (require `gates:assign`).

**Testing**:
- `Unit: assign wide-body to narrow stand (wingspan exceeds) → ConstraintViolation`
- `Unit: assign category F to stand max C → ConstraintViolation`
- `Unit: adjacency block — assigning cat E to 23L blocks 23R → violation when 23R occupied`
- `Integration: two overlapping flights same stand → exclusion constraint rejects second`
- `Integration: valid assignment → 200, flight.stand_id set, audit row written`

#### 4.2 — Conflict detection & impact graph
**What**: Detect stand/gate conflicts and build a dependency graph for cascade impact analysis (Suggestion 4 graph layer).

**Design**:
- `graph_edges(src_type, src_id, dst_type, dst_id, edge_type, weight, valid_from, valid_to)` table; edge types: `occupies`, `blocks`, `linked_turnaround`, `connecting_pax`, `crew_assigned`.
- `services/conflict.detect()` scans upcoming occupancy for overlaps and constraint breaches → produces `Conflict` records (severity, flights involved, suggested window).
- `services/conflict.impacted(flight_id)` runs a recursive CTE over `graph_edges` to return all downstream-affected flights/resources.

**Testing**:
- `Unit: two flights overlapping on a stand → one Conflict with both flight ids`
- `Unit: recursive impact from delayed arrival → returns linked departure + crew + connecting flights`
- `Integration: resolving a conflict by reassignment clears it from detect() output`

#### 4.3 — Real-time occupancy WebSocket feed
**What**: Push live stand/gate occupancy and conflicts to dashboards.

**Design**:
- `services/events.publish(channel, payload)` → Redis Pub/Sub on assignment/status changes.
- `GET /api/v1/ws/operations` WebSocket subscribes a client (tenant-scoped) to `flight.updated`, `stand.assigned`, `conflict.detected` events.

**Testing**:
- `Integration: assign stand → connected WS client receives stand.assigned within 1s`
- `Integration: WS connection without valid token → closed 4401`
- `Integration: tenant A client does not receive tenant B events`

---

## Phase 5: Ground Handling, Turnaround & Resources

### Purpose
Coordinate the physical turnaround on the ground: ground-handler contracts, turnaround processes and tasks, crew, and shared resources (GPU, GSE, check-in desks, baggage belts). After this phase a turnaround can be planned, tracked task-by-task, and reported on — the "ground handling coordination" MVP feature.

### Tasks

#### 5.1 — Ground handling & turnaround models/services
**What**: Implement `ground_handlers`, `ground_handling_contracts`, `turnaround_processes`, `turnaround_tasks` per Suggestion 1.

**Design**:
- Turnaround auto-created when a linked arrival reaches `arrived`/AIBT; default task list generated per aircraft type (deboarding, cleaning, catering, fueling, cargo, baggage, boarding, pushback) with sequence + planned windows.
- Task state machine: `pending → in_progress → completed | skipped | delayed`.
- Turnaround status derived from task states; flips to `delayed` when critical-path task overruns.

**Testing**:
- `Unit: arrival marked arrived (linked dep) → turnaround + default tasks created`
- `Unit: critical-path fueling delayed → turnaround status 'delayed'`
- `Integration: PATCH task to completed → progress counters update`

#### 5.2 — Crew & shift management
**What**: Implement `crew_members`, `crew_teams`, `crew_team_members`, `crew_shifts` with ISO 45001 rest-period checks.

**Design**:
- Assign crew/teams to turnaround tasks (`turnaround_tasks.assigned_crew_id`).
- Shift validation rejects assignments outside an active shift or violating mandatory rest (ISO 45001): configurable min rest between shifts, max continuous duty.
- Certification gating: task requiring `pushback` certification only assignable to certified crew.

**Testing**:
- `Unit: assign crew to pushback task without certification → ValidationError`
- `Unit: shift violating min-rest → RestPeriodViolation`
- `Integration: assign team to task → task.assigned_crew_id set`

#### 5.3 — Resource allocation (GSE, desks, belts)
**What**: Implement `resource_types`, `resources`, `resource_allocations`, `checkin_desks`/allocations, `baggage_belts`/allocations.

**Design**:
- Time-windowed allocation with `tstzrange` exclusion to prevent double-booking a resource.
- Endpoints to allocate/release resources to flights/stands/turnaround tasks.
- Belt allocation records first_bag/last_bag for ACRIS/SLA reporting.

**Testing**:
- `Integration: double-book GPU overlapping window → rejected`
- `Integration: allocate belt to flight, record first/last bag → retrievable`
- `Unit: release resource → status returns to available`

---

## Phase 6: Passenger Flow, Reporting, FIDS & Frontend MVP

### Purpose
Deliver the operator-facing surface and the remaining MVP table-stakes: passenger queue visibility, reporting/analytics, FIDS output, and the Next.js operational dashboard. After this phase the MVP is feature-complete: a usable platform with live boards, gate/stand timeline, turnaround monitor, and queue/wait-time views.

### Tasks

#### 6.1 — Passenger flow (ACRIS-aligned) ingestion & API
**What**: Implement `checkpoints`, `checkpoint_queues`, `measurement_devices`, `passenger_queue_measurements` and ACRIS-compatible endpoints.

**Design**:
- `POST /api/v1/measurements` ingests queue measurements (length, wait_sec, throughput).
- `GET /api/v1/acris/passenger-wait-times?airport=…&checkpoint=…` returns **ACRIS Passenger Wait Times** OpenAPI 3.0.1-shaped responses (export the spec to `openapi/acris-passenger-wait-times.yaml`).
- Measurements table partitioned by month for time-series performance.

**Testing**:
- `Integration: POST measurement → GET ACRIS endpoint returns current wait time`
- `Contract: generated ACRIS response validates against committed OpenAPI 3.0.1 schema`
- `Integration: query by checkpoint UUID → only that checkpoint's queues`

#### 6.2 — Reporting & analytics API
**What**: Operational reports — punctuality (OTP), delay-code breakdown, stand utilisation, turnaround performance.

**Design**:
- `GET /api/v1/reports/punctuality?airport=&from=&to=` → on-time % (within 15 min of schedule), by airline/terminal.
- `GET /api/v1/reports/delays` → IATA delay-code histogram + avg minutes (query pattern from Suggestion 2 analytics example).
- `GET /api/v1/reports/stand-utilisation` → occupancy hours per stand.
- CSV and JSON output (`Accept` header or `?format=csv`).

**Testing**:
- `Integration: seed flights with known delays → punctuality report matches expected %`
- `Unit: delay histogram aggregates by code correctly`
- `Integration: ?format=csv → text/csv with header row`

#### 6.3 — FIDS & notifications
**What**: Implement `fids_displays`, `notification_rules`, and outbound notification fan-out.

**Design**:
- `GET /api/v1/fids/{display_code}` returns the flight list for a display (filtered by type departures/arrivals/gate/baggage).
- `notification_rules` evaluated on operational events; channels: email, webhook, FIDS, WS. Fan-out via `tasks.notify`.
- Rule condition is JSONB filter (e.g. `{"event":"flight.delayed","delay_minutes_gt":30}`).

**Testing**:
- `Integration: departures FIDS endpoint → only departures, sorted by scheduled_time`
- `Integration (mocked): flight delayed > rule threshold → webhook called once`
- `Unit: rule condition not met → no notification`

#### 6.4 — Next.js operational dashboard
**What**: The MVP frontend: live flight board, gate/stand Gantt timeline, turnaround monitor, queue view.

**Design**:
- App Router pages under `(dashboard)`: `/flights` (live board, WS-updated), `/gates` (visx horizontal timeline of stand/gate allocations with conflict highlighting), `/turnarounds` (task progress per active turnaround), `/pax` (queue wait-time tiles).
- `lib/api.ts` typed client (generated from OpenAPI), `lib/ws.ts` WebSocket subscription, OIDC login.
- Conflicts rendered red on the Gantt; clicking a flight opens detail with time/disruption history.

**Testing**:
- `Component (Vitest): flight board renders rows from mock API, applies delayed styling`
- `Component: Gantt renders overlapping allocations as conflict (red)`
- `E2E (Playwright): login → flight board loads → assign gate from UI → row updates live via WS`
- `E2E: turnaround monitor shows task progress advancing`

---

## Phase 7: AI Gate/Stand Optimisation & Conflict Auto-Resolution

### Purpose
Deliver the headline differentiator: constraint-based optimisation that assigns the whole flight schedule to stands/gates optimally, plus AI auto-resolution that proposes fixes when conflicts arise. After this phase the platform moves from manual to assisted/automated assignment — the v1.1 "constraint-based optimisation" and the AI-native "gate conflict prediction and automated resolution".

### Tasks

#### 7.1 — CP-SAT assignment optimiser
**What**: Optimise stand/gate assignment for a planning window using OR-Tools CP-SAT.

**Design**:
- `services/assignment.optimise(airport_id, window)`:
  - Decision vars: flight→stand binary assignment.
  - Hard constraints: clearance (wingspan/length/category), one flight per stand per time interval, adjacency blocks, contact-stand preference for jet-bridge-required flights, towing rules.
  - Objective (weighted): maximise contact-stand usage, minimise tows, minimise walking distance (gate→checkpoint), honour airline stand preferences.
- Runs as Celery task; returns a proposed assignment set the operator can accept/reject (not auto-applied by default).
- Time-limited solve (configurable, default 30s) returning best-found solution.

**Testing**:
- `Unit: 10 flights / 5 stands feasible → all assigned, no clearance violation`
- `Unit: infeasible (more concurrent wide-bodies than capable stands) → returns partial + flags unassigned`
- `Unit: objective prefers contact stands when available`
- `Integration: optimise task → proposal persisted, operator accept applies assignments`

#### 7.2 — Conflict auto-resolution
**What**: When a delay creates a conflict, propose minimal-disruption reassignments.

**Design**:
- On `conflict.detected`, `services/conflict.resolve(conflict)` runs a localised CP-SAT re-solve over only the impacted subgraph (from 4.2) — reassign the fewest flights to clear the conflict.
- Produces ranked resolution options with rationale; surfaced via `POST /api/v1/conflicts/{id}/resolve` (returns options) and WS push.

**Testing**:
- `Unit: single overlap → single-reassignment option returned`
- `Unit: cascade conflict → multi-step resolution ranked by flights moved`
- `Integration: accept a resolution option → assignments updated, conflict cleared, audited`

---

## Phase 8: A-CDM, Predictive ML & NL Briefings

### Purpose
Complete the v1.1 collaborative and predictive capabilities and the remaining AI-native features: A-CDM milestone management with multi-stakeholder sharing, predictive delay/turnaround-risk/crew-demand models, and natural-language operations briefings. After this phase the platform is a full A-CDM-capable, predictive, AI-native operations system.

### Tasks

#### 8.1 — A-CDM milestone management
**What**: Implement `acdm_milestones` with TOBT/TSAT/TTOT/CTOT lifecycle and AIDX-based sharing.

**Design**:
- Milestone update endpoints (TOBT declared by handler/airline, TSAT issued, actuals recorded) with role-gated authZ (only handlers set TOBT, etc.).
- CTOT ingestion from EUROCONTROL NM (mTLS B2B per standards.md) when configured.
- Milestone changes emit AIDX (3.2) to subscribed stakeholders.
- 16-milestone wide-table per Suggestion 1 design decision (single-row fetch for dashboards).

**Testing**:
- `Unit: airline role setting TSAT → 403 (only ATC)`
- `Integration: handler declares TOBT → milestone set, AIDX emitted to subscribers`
- `Integration: CTOT received → ttot recalculated`

#### 8.2 — Predictive ML models
**What**: Train and serve delay prediction, turnaround at-risk scoring, and crew-demand forecasting.

**Design**:
- `ml/features.py` builds feature frames from historical flights/turnarounds/milestones/audit history.
- Models (XGBoost): `delay.predict(flight)` → expected departure delay minutes + probability; `turnaround_risk.score(turnaround)` → P(exceeds buffer) updated as tasks progress; `crew_demand.forecast(airport, shift)` → required headcount per role from forecast flight waves.
- Served via `POST /api/v1/ai/predict/...`; turnaround at-risk emits `TurnaroundAtRisk` (WS + notification) flagging at-risk departures "minutes before delays cascade".
- Training as offline Celery task with model versioning; explainability via SHAP feature contributions returned alongside predictions.

**Testing**:
- `Unit: feature pipeline on fixture history → expected feature columns, no NaN leakage`
- `Unit: turnaround with critical task delayed → risk score increases`
- `Integration: predict endpoint returns delay minutes + top SHAP factors`
- `Metric test: trained model beats naive baseline (mean delay) on held-out fixture set`

#### 8.3 — Natural-language operations briefings
**What**: LLM-generated shift handovers, delay reports, and airline notifications from operational data.

**Design**:
- `llm/client.py` LiteLLM wrapper (provider/model from config, prompt caching enabled).
- `llm/prompts.py` templates, e.g. shift-handover system prompt:
  > "You are an airport duty-manager assistant. Summarise the operational state for shift handover. Use only the supplied JSON facts. Output sections: Current Disruptions, At-Risk Turnarounds, Stand Conflicts, Notable Delays, Outlook. Be concise and factual; never invent flights or times."
  User content = structured JSON (active flights, conflicts, at-risk turnarounds, delay summary).
- `POST /api/v1/ai/briefing?type=handover|delay_report|airline_notice` → generated text + the source facts used (for audit/GDPR traceability).
- GDPR: pax personal data excluded from LLM payloads (counts only — data minimisation per standards.md).

**Testing**:
- `Unit (mocked LLM): handover request → prompt includes only supplied facts, no PII fields`
- `Integration (mocked LLM): briefing endpoint → text + facts returned, audited`
- `Unit: delay-report template populated with correct delay codes from data`

---

## Phase 9: Sustainability, Hardening & Release

### Purpose
Add the sustainability overlay (a named AI-native advantage and ISO 14001 alignment), and bring the platform to production quality: security hardening, GDPR controls, observability, OpenAPI publication, and deployment. After this phase the platform is releasable.

### Tasks

#### 9.1 — Sustainability (carbon/noise) analytics
**What**: Compute and overlay carbon/noise metrics on gate assignment and reporting (ISO 14001).

**Design**:
- Estimate APU-usage minutes (stand without GPU/PCA → higher APU burn), taxi/towing fuel, and idling from milestone deltas; emit per-flight and per-day CO₂/noise estimates.
- Optimiser (7.1) gains an optional objective term: prefer GPU/PCA-equipped contact stands to reduce APU usage.
- `GET /api/v1/reports/sustainability` → CO₂/APU/noise by airline/terminal/day.

**Testing**:
- `Unit: flight on stand without GPU → higher APU-minutes estimate than GPU stand`
- `Integration: enabling sustainability objective shifts optimiser toward GPU stands`
- `Integration: sustainability report aggregates daily totals`

#### 9.2 — Security & GDPR hardening
**What**: OWASP API Top 10 pass, GDPR data controls, secrets, and rate limiting review.

**Design**:
- OWASP review: object-level authZ (RLS + explicit checks), no excessive data exposure (response models exclude internal fields), rate limiting on all public/partner endpoints, input validation everywhere.
- GDPR: data-minimisation on pax data, purpose-limitation tags, retention/erasure job for personal data, configurable PNR field redaction.
- Secrets via env/secret manager; JWT keys rotated; mTLS for B2B feeds.

**Testing**:
- `Integration: BOLA attempt (access other tenant's flight by id) → 404/403`
- `Integration: response model excludes internal/audit fields`
- `Integration: erasure request removes pax personal fields, retains anonymised counts`
- `Security CI: dependency + SAST scan passes`

#### 9.3 — Observability, OpenAPI publication & deployment
**What**: Logging/metrics/tracing, published OpenAPI 3.1 spec, and production deployment artefacts.

**Design**:
- Structured JSON logging with correlation IDs; Prometheus metrics (request latency, queue depth, optimiser solve time, ingestion lag); OpenTelemetry traces.
- Export OpenAPI 3.1 from FastAPI; publish ACRIS-compatible specs to `openapi/`; CI fails on undocumented endpoint drift.
- Production `docker-compose.prod.yml` + Helm chart (optional) ; healthchecks, migrations-on-deploy, Celery autoscaling.

**Testing**:
- `Integration: every endpoint appears in generated OpenAPI 3.1 spec`
- `CI: OpenAPI diff gate — undocumented endpoint fails build`
- `Smoke E2E: docker compose up → health green, login → flight board loads → assign gate end-to-end`
- `Integration: Prometheus /metrics exposes optimiser_solve_seconds`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation, Schema & Multi-Tenancy        ─── required by everything
    │
Phase 2: AODB Core (Flights & Schedules)           ─── requires Phase 1
    │
Phase 3: SSIM & AIDX Integration                   ─── requires Phase 2
    │
    ├── Phase 4: Gate & Stand Mgmt + Conflicts      ─── requires Phase 2 (3 optional)
    │       │
    │       ├── Phase 5: Ground Handling/Turnaround ─── requires Phase 2; parallel with Phase 6
    │       │       │
    │       │   Phase 7: AI Optimisation & Auto-Resolve ─ requires Phase 4 (+5 for resource-aware)
    │       │
    │       └── Phase 6: Pax Flow, Reporting, FIDS, Frontend MVP ─ requires Phase 2/4; parallel with Phase 5
    │
Phase 8: A-CDM, Predictive ML, NL Briefings        ─── requires Phase 3, 5, 6
    │
Phase 9: Sustainability, Hardening & Release       ─── requires Phase 7, 8
```

**Parallelism opportunities**
- **Phases 5 and 6** can be built concurrently once Phase 4 is done (different teams: ground/resources vs frontend/reporting).
- Within Phase 6, the **frontend (6.4)** can start against mocked APIs as soon as the OpenAPI shapes from Phases 2/4 are stable.
- **ML training (8.2)** and **NL briefings (8.3)** are independent of each other and can be parallelised.
- Provider clients (**3.4**) are independent of SSIM/AIDX parsing (**3.1/3.2**) and can be developed in parallel.

---

## Definition of Done (per phase)

A phase is complete only when **all** of the following hold:

1. All tasks in the phase are implemented.
2. All unit and integration tests for the phase pass; new code has meaningful coverage of happy-path and edge cases.
3. `ruff check` and `ruff format --check` pass (and `eslint`/`prettier` for frontend phases).
4. `mypy` type checking passes with no new errors.
5. `alembic upgrade head` and `downgrade` run cleanly; new migrations are committed and reviewed (schema phases).
6. `docker compose up` builds and the affected feature works end-to-end.
7. New configuration options are documented in `.env.example` and the README.
8. New API endpoints appear in the auto-generated OpenAPI 3.1 spec; ACRIS-facing endpoints validate against the committed OpenAPI 3.0.1 schema.
9. New tenant-scoped tables have RLS policies and pass the cross-tenant isolation test.
10. Operational writes produce audit-log entries.
11. No PII is sent to external LLM/provider calls beyond what data-minimisation permits (AI/integration phases).
```
