# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Airport Operations Management · Created: 2026-05-22

## Philosophy

This model treats every operational change as an immutable event appended to a central event store. The event store is the single source of truth; all queryable state (flight boards, gate assignments, turnaround status) is derived by replaying or projecting events into materialized read models. This is the CQRS (Command Query Responsibility Segregation) pattern applied to airport operations.

The rationale is rooted in two requirements that are uniquely strong in aviation: (1) complete audit trails — regulators, airlines, and insurers need to reconstruct exactly what was known and decided at any point in time; and (2) temporal queries — "what gate was flight BA123 assigned to at 14:32 UTC?" is a routine question during delay investigations and is difficult to answer with mutable relational tables. Event sourcing makes temporal reconstruction a first-class capability rather than an afterthought.

Real-world aviation systems already operate event-centrically: AIDX messages are events (flight created, time updated, gate changed), A-CDM milestones are timestamped state transitions, and SSIM schedule changes arrive as SSM (Standard Schedule Messages) that represent deltas. This model aligns the database architecture with the inherent event-driven nature of the domain. The trade-off is increased system complexity — developers must understand event replay, projection, and eventual consistency — but the payoff is unmatched auditability and the ability to power AI analytics from a complete operational history.

**Best for:** Airports with strict regulatory audit requirements, AI-driven analytics on operational patterns, and teams comfortable with event-driven architecture.

**Trade-offs:**
- (+) Complete, immutable audit trail with zero additional effort
- (+) Temporal queries ("state at time T") are trivial — replay events up to T
- (+) Natural alignment with AIDX/SSIM event-based message formats
- (+) AI/ML analytics can consume the event stream directly for pattern detection
- (+) Easy to add new read models without changing the write path
- (-) Higher system complexity: developers must understand event sourcing and projections
- (-) Eventual consistency between event store and read models (typically milliseconds)
- (-) Event schema evolution requires careful versioning (upcasting)
- (-) Debugging requires understanding both events and projections
- (-) Read model rebuilds can be slow for large event histories

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IATA AIDX | Each AIDX message becomes one or more events in the event store; event types map to AIDX message types (FlightCreated, FlightTimeUpdated, etc.) |
| IATA SSIM / SSM | SSM schedule change messages map directly to ScheduleChangeRequested events; the event log becomes a persistent SSM history |
| A-CDM / EUROCONTROL | A-CDM milestones are modeled as milestone events (TOBTDeclared, TSATIssued, AOBTRecorded); the milestone read model materializes current state |
| ACRIS Semantic Model | Read models for passenger queue measurements project ACRIS-compatible views from QueueMeasured events |
| ICAO Annex 14 | Stand constraint validations run as event handlers that reject invalid GateAssigned events |
| ISO 8601 | All event timestamps use ISO 8601 with timezone (stored as TIMESTAMPTZ) |

---

## Event Store

```sql
-- ============================================================
-- EVENT STORE (immutable, append-only)
-- ============================================================

CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,              -- aggregate root ID (e.g. flight ID, stand ID)
    stream_type     VARCHAR(100) NOT NULL,       -- aggregate type: Flight, Stand, Turnaround, etc.
    event_type      VARCHAR(150) NOT NULL,       -- e.g. FlightCreated, GateAssigned, MilestoneUpdated
    event_version   INTEGER NOT NULL,            -- sequence number within stream (for ordering)
    
    -- Event payload
    payload         JSONB NOT NULL,             -- full event data
    metadata        JSONB NOT NULL DEFAULT '{}', -- correlation_id, causation_id, user_id, source_system
    
    -- Tenant isolation
    tenant_id       UUID NOT NULL,
    
    -- Immutable timestamp
    occurred_at     TIMESTAMPTZ NOT NULL,        -- when the event actually occurred in the real world
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),  -- when it was persisted
    
    -- Optimistic concurrency control
    UNIQUE (stream_id, event_version)
);

-- Primary query: all events for a given aggregate, in order
CREATE INDEX idx_event_store_stream ON event_store(stream_id, event_version);

-- Temporal queries: all events of a type within a time range
CREATE INDEX idx_event_store_type_time ON event_store(event_type, occurred_at);

-- Tenant scoping
CREATE INDEX idx_event_store_tenant ON event_store(tenant_id, occurred_at);

-- Correlation tracking (for tracing a chain of events from a single trigger)
CREATE INDEX idx_event_store_correlation ON event_store USING gin((metadata->'correlation_id'));
```

### Event Type Taxonomy

```sql
-- ============================================================
-- EVENT TYPE REFERENCE (for documentation, not enforced via FK)
-- ============================================================

-- Flight lifecycle events:
--   FlightCreated              — new flight record from SSIM/AIDX
--   FlightScheduleUpdated      — STA/STD changed
--   FlightEstimateUpdated      — ETA/ETD revised
--   FlightActualRecorded       — ATA/ATD recorded
--   FlightStatusChanged        — status transition (scheduled → delayed → boarding → departed)
--   FlightCancelled            — flight cancelled
--   FlightDiverted             — flight diverted to alternate airport
--   FlightPaxCountUpdated      — passenger count updated
--   FlightDelayReported        — IATA delay code recorded

-- Gate/Stand events:
--   GateAssigned               — gate assigned to flight
--   GateUnassigned             — gate unassigned from flight
--   StandAssigned              — stand assigned to flight
--   StandUnassigned            — stand unassigned
--   StandConflictDetected      — two flights overlap on same stand
--   StandConflictResolved      — conflict resolved (reassignment or schedule change)

-- A-CDM milestone events:
--   TOBTDeclared               — Target Off-Block Time declared by handler/airline
--   TOBTUpdated                — TOBT revised
--   TSATIssued                 — Target Start-Up Approval Time issued by ATC
--   TTOTCalculated             — Target Take-Off Time calculated
--   CTOTReceived               — Calculated Take-Off Time from network manager
--   AOBTRecorded               — Actual Off-Block Time recorded
--   ATOTRecorded               — Actual Take-Off Time
--   ALDTRecorded               — Actual Landing Time
--   AIBTRecorded               — Actual In-Block Time

-- Turnaround events:
--   TurnaroundStarted          — turnaround process begins (after AIBT)
--   TurnaroundTaskStarted      — specific task (cleaning, fueling, etc.) started
--   TurnaroundTaskCompleted    — specific task completed
--   TurnaroundTaskDelayed      — task running behind schedule
--   TurnaroundCompleted        — aircraft ready for departure
--   TurnaroundAtRisk           — AI prediction: turnaround may exceed buffer

-- Resource events:
--   ResourceAllocated          — resource assigned to flight/stand
--   ResourceDeallocated        — resource released
--   CheckinDeskOpened          — desk opened for flight/airline
--   CheckinDeskClosed          — desk closed
--   BaggageBeltAssigned        — belt assigned to arriving flight
--   BaggageBeltFirstBag        — first bag on belt
--   BaggageBeltLastBag         — last bag delivered

-- Passenger flow events:
--   QueueMeasured              — checkpoint queue length/wait time measurement
--   CheckpointCapacityChanged  — lanes opened/closed at checkpoint

-- Example event payload for FlightCreated:
-- {
--   "airline_iata": "BA",
--   "flight_number": "123",
--   "direction": "A",
--   "origin_iata": "JFK",
--   "destination_iata": "LHR",
--   "scheduled_date": "2026-06-15",
--   "scheduled_time": "2026-06-15T06:30:00Z",
--   "aircraft_type_iata": "789",
--   "service_type": "J",
--   "source_message": "AIDX"
-- }

-- Example event payload for GateAssigned:
-- {
--   "flight_id": "a1b2c3d4-...",
--   "gate_code": "A14",
--   "stand_code": "501",
--   "assigned_by": "auto_optimizer",
--   "reason": "constraint_based_assignment",
--   "previous_gate": null
-- }

-- Example event payload for TOBTDeclared:
-- {
--   "flight_id": "a1b2c3d4-...",
--   "tobt": "2026-06-15T07:15:00Z",
--   "declared_by": "handler_swissport",
--   "revision": 1
-- }
```

---

## Materialized Read Models (Projections)

```sql
-- ============================================================
-- READ MODEL: Current Flight State
-- (Materialized by projecting Flight* and Gate/Stand events)
-- ============================================================

CREATE TABLE rm_flights (
    flight_id           UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    airport_id          UUID NOT NULL,
    airline_iata        CHAR(2) NOT NULL,
    flight_number       VARCHAR(10) NOT NULL,
    direction           CHAR(1) NOT NULL,
    origin_iata         CHAR(3),
    destination_iata    CHAR(3),
    aircraft_type_iata  CHAR(3),
    aircraft_registration VARCHAR(20),
    
    scheduled_date      DATE NOT NULL,
    scheduled_time      TIMESTAMPTZ NOT NULL,
    estimated_time      TIMESTAMPTZ,
    actual_time         TIMESTAMPTZ,
    
    terminal_code       VARCHAR(10),
    gate_code           VARCHAR(20),
    stand_code          VARCHAR(20),
    
    flight_status       VARCHAR(30) NOT NULL,
    
    pax_booked          INTEGER,
    pax_checked_in      INTEGER,
    pax_boarded         INTEGER,
    
    -- A-CDM milestones (denormalized for dashboard queries)
    tobt                TIMESTAMPTZ,
    tsat                TIMESTAMPTZ,
    ttot                TIMESTAMPTZ,
    aobt                TIMESTAMPTZ,
    atot                TIMESTAMPTZ,
    aldt                TIMESTAMPTZ,
    aibt                TIMESTAMPTZ,
    
    linked_flight_id    UUID,
    
    last_event_id       UUID NOT NULL,  -- tracks which event this projection is current to
    last_updated        TIMESTAMPTZ NOT NULL,
    
    -- Delay info (latest)
    delay_code          CHAR(2),
    delay_minutes       INTEGER
);

CREATE INDEX idx_rm_flights_airport_date ON rm_flights(airport_id, scheduled_date);
CREATE INDEX idx_rm_flights_status ON rm_flights(flight_status);
CREATE INDEX idx_rm_flights_gate ON rm_flights(gate_code);
CREATE INDEX idx_rm_flights_stand ON rm_flights(stand_code);
CREATE INDEX idx_rm_flights_tenant ON rm_flights(tenant_id, scheduled_date);

-- ============================================================
-- READ MODEL: Current Gate/Stand Occupancy
-- ============================================================

CREATE TABLE rm_stand_occupancy (
    stand_id            UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    airport_id          UUID NOT NULL,
    stand_code          VARCHAR(20) NOT NULL,
    terminal_code       VARCHAR(10),
    
    current_flight_id   UUID,
    current_airline     CHAR(2),
    current_flight_num  VARCHAR(10),
    
    occupied_since      TIMESTAMPTZ,
    expected_departure  TIMESTAMPTZ,
    
    next_flight_id      UUID,
    next_arrival        TIMESTAMPTZ,
    
    status              VARCHAR(30) NOT NULL DEFAULT 'vacant',
    -- vacant, occupied, blocked, maintenance
    
    last_event_id       UUID NOT NULL,
    last_updated        TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_stand_occ_airport ON rm_stand_occupancy(airport_id);
CREATE INDEX idx_rm_stand_occ_status ON rm_stand_occupancy(status);

-- ============================================================
-- READ MODEL: Turnaround Dashboard
-- ============================================================

CREATE TABLE rm_turnarounds (
    turnaround_id       UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    flight_id           UUID NOT NULL,
    flight_number       VARCHAR(10) NOT NULL,
    airline_iata        CHAR(2) NOT NULL,
    stand_code          VARCHAR(20),
    
    planned_start       TIMESTAMPTZ,
    planned_end         TIMESTAMPTZ,
    actual_start        TIMESTAMPTZ,
    actual_end          TIMESTAMPTZ,
    
    status              VARCHAR(30) NOT NULL,
    at_risk             BOOLEAN DEFAULT FALSE,
    
    -- Task progress (denormalized counts)
    total_tasks         INTEGER DEFAULT 0,
    completed_tasks     INTEGER DEFAULT 0,
    delayed_tasks       INTEGER DEFAULT 0,
    
    -- Critical path task status
    fueling_status      VARCHAR(30),
    catering_status     VARCHAR(30),
    cleaning_status     VARCHAR(30),
    boarding_status     VARCHAR(30),
    
    last_event_id       UUID NOT NULL,
    last_updated        TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_turnarounds_flight ON rm_turnarounds(flight_id);
CREATE INDEX idx_rm_turnarounds_status ON rm_turnarounds(status);
CREATE INDEX idx_rm_turnarounds_at_risk ON rm_turnarounds(at_risk) WHERE at_risk = TRUE;

-- ============================================================
-- READ MODEL: Passenger Queue Current State (ACRIS-compatible)
-- ============================================================

CREATE TABLE rm_checkpoint_queues (
    queue_id            UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    airport_id          UUID NOT NULL,
    checkpoint_code     VARCHAR(50) NOT NULL,
    checkpoint_type     VARCHAR(50) NOT NULL,
    queue_type          VARCHAR(50) NOT NULL,
    terminal_code       VARCHAR(10),
    
    current_length      INTEGER,
    current_wait_sec    INTEGER,
    current_throughput  NUMERIC(6,2),
    
    last_measured_at    TIMESTAMPTZ,
    last_event_id       UUID NOT NULL,
    last_updated        TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_queues_airport ON rm_checkpoint_queues(airport_id);

-- ============================================================
-- READ MODEL: Resource Allocation Timeline
-- ============================================================

CREATE TABLE rm_resource_allocations (
    allocation_id       UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    resource_type       VARCHAR(50) NOT NULL,
    resource_code       VARCHAR(50) NOT NULL,
    flight_id           UUID,
    stand_code          VARCHAR(20),
    
    allocated_from      TIMESTAMPTZ NOT NULL,
    allocated_to        TIMESTAMPTZ NOT NULL,
    status              VARCHAR(30) NOT NULL,
    
    last_event_id       UUID NOT NULL,
    last_updated        TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_res_alloc_resource ON rm_resource_allocations(resource_code, allocated_from);
CREATE INDEX idx_rm_res_alloc_flight ON rm_resource_allocations(flight_id);
```

---

## Infrastructure Reference Tables

```sql
-- ============================================================
-- INFRASTRUCTURE (mutable reference data, not event-sourced)
-- These are managed via standard CRUD — they change infrequently.
-- ============================================================

CREATE TABLE ref_airports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    iata_code       CHAR(3) NOT NULL,
    icao_code       CHAR(4) NOT NULL,
    name            VARCHAR(300) NOT NULL,
    city            VARCHAR(200),
    country_code    CHAR(2) NOT NULL,
    timezone        VARCHAR(50) NOT NULL,
    latitude        NUMERIC(9,6),
    longitude       NUMERIC(9,6),
    elevation_ft    INTEGER,
    acdm_enabled    BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ref_terminals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    airport_id      UUID NOT NULL REFERENCES ref_airports(id),
    code            VARCHAR(10) NOT NULL,
    name            VARCHAR(200) NOT NULL,
    is_international BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ref_stands (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    airport_id      UUID NOT NULL REFERENCES ref_airports(id),
    terminal_id     UUID REFERENCES ref_terminals(id),
    code            VARCHAR(20) NOT NULL,
    stand_type      VARCHAR(30) NOT NULL,
    max_wingspan_m  NUMERIC(5,2),
    max_icao_cat    CHAR(1),
    has_jetbridge   BOOLEAN NOT NULL DEFAULT FALSE,
    has_gpu         BOOLEAN NOT NULL DEFAULT FALSE,
    has_pca         BOOLEAN NOT NULL DEFAULT FALSE,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, code)
);

CREATE TABLE ref_gates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    airport_id      UUID NOT NULL REFERENCES ref_airports(id),
    terminal_id     UUID NOT NULL REFERENCES ref_terminals(id),
    stand_id        UUID REFERENCES ref_stands(id),
    code            VARCHAR(20) NOT NULL,
    gate_type       VARCHAR(30) NOT NULL,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, code)
);

CREATE TABLE ref_airlines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    iata_code       CHAR(2) NOT NULL UNIQUE,
    icao_code       CHAR(3),
    name            VARCHAR(300) NOT NULL,
    country_code    CHAR(2),
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ref_aircraft_types (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    iata_code       CHAR(3) NOT NULL UNIQUE,
    icao_code       CHAR(4),
    name            VARCHAR(200) NOT NULL,
    wingspan_m      NUMERIC(5,2),
    length_m        NUMERIC(5,2),
    icao_category   CHAR(1),
    max_passengers  INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ref_checkpoints (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    airport_id      UUID NOT NULL REFERENCES ref_airports(id),
    terminal_id     UUID NOT NULL REFERENCES ref_terminals(id),
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(200) NOT NULL,
    checkpoint_type VARCHAR(50) NOT NULL,
    lane_count      INTEGER,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ref_ground_handlers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    name            VARCHAR(300) NOT NULL,
    iata_code       VARCHAR(10),
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Users and Access Control

```sql
-- ============================================================
-- USERS & RBAC (standard mutable tables)
-- ============================================================

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    email           VARCHAR(320) NOT NULL UNIQUE,
    display_name    VARCHAR(200) NOT NULL,
    auth_provider   VARCHAR(50) NOT NULL DEFAULT 'local',
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    last_login      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    name            VARCHAR(100) NOT NULL,
    permissions     TEXT[] NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_roles (
    user_id         UUID NOT NULL REFERENCES users(id),
    role_id         UUID NOT NULL REFERENCES roles(id),
    airport_id      UUID REFERENCES ref_airports(id),
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, role_id, airport_id)
);
```

---

## Snapshots (Performance Optimization)

```sql
-- ============================================================
-- SNAPSHOTS (periodic aggregate snapshots to avoid full replay)
-- ============================================================

CREATE TABLE event_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(100) NOT NULL,
    snapshot_version INTEGER NOT NULL,          -- event_version this snapshot is current to
    state           JSONB NOT NULL,             -- serialized aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, snapshot_version)
);

CREATE INDEX idx_snapshots_stream ON event_snapshots(stream_id, snapshot_version DESC);

-- Example snapshot state for a Flight aggregate:
-- {
--   "flight_id": "a1b2c3d4-...",
--   "airline_iata": "BA",
--   "flight_number": "123",
--   "direction": "A",
--   "scheduled_time": "2026-06-15T06:30:00Z",
--   "estimated_time": "2026-06-15T06:45:00Z",
--   "actual_time": null,
--   "gate_code": "A14",
--   "stand_code": "501",
--   "status": "delayed",
--   "milestones": { "tobt": "...", "tsat": "..." },
--   "delay_codes": [{"code": "81", "minutes": 15}],
--   "version": 47
-- }
```

---

## Example Queries

### Temporal Query: "What gate was BA123 on at 14:32 UTC?"

```sql
-- Replay GateAssigned/GateUnassigned events up to a point in time
WITH gate_events AS (
    SELECT
        payload->>'gate_code' AS gate_code,
        event_type,
        occurred_at,
        ROW_NUMBER() OVER (ORDER BY occurred_at DESC) AS rn
    FROM event_store
    WHERE stream_id = (
        SELECT flight_id FROM rm_flights
        WHERE airline_iata = 'BA' AND flight_number = '123'
          AND scheduled_date = '2026-06-15'
    )
    AND event_type IN ('GateAssigned', 'GateUnassigned')
    AND occurred_at <= '2026-06-15T14:32:00Z'
    ORDER BY occurred_at DESC
)
SELECT gate_code FROM gate_events WHERE rn = 1 AND event_type = 'GateAssigned';
```

### Operational Query: "All at-risk turnarounds right now"

```sql
-- Simple read model query (no event replay needed)
SELECT
    t.flight_number,
    t.airline_iata,
    t.stand_code,
    t.planned_end,
    t.completed_tasks,
    t.total_tasks,
    t.fueling_status,
    t.boarding_status
FROM rm_turnarounds t
WHERE t.tenant_id = $1
  AND t.at_risk = TRUE
  AND t.status = 'in_progress'
ORDER BY t.planned_end ASC;
```

### Analytics Query: "Average delay by delay code for last 30 days"

```sql
-- Query the event store directly for analytics
SELECT
    payload->>'delay_code' AS delay_code,
    COUNT(*) AS occurrences,
    AVG((payload->>'delay_minutes')::int) AS avg_minutes
FROM event_store
WHERE event_type = 'FlightDelayReported'
  AND tenant_id = $1
  AND occurred_at >= now() - INTERVAL '30 days'
GROUP BY payload->>'delay_code'
ORDER BY occurrences DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 1 | Single append-only event table (partitionable by month) |
| Snapshots | 1 | Periodic aggregate snapshots |
| Read Models | 5 | rm_flights, rm_stand_occupancy, rm_turnarounds, rm_checkpoint_queues, rm_resource_allocations |
| Reference Data | 8 | ref_airports, ref_terminals, ref_stands, ref_gates, ref_airlines, ref_aircraft_types, ref_checkpoints, ref_ground_handlers |
| Users & RBAC | 3 | users, roles, user_roles |
| **Total** | **18** | Plus additional read models as needed |

---

## Key Design Decisions

1. **Single event table vs. per-aggregate tables:** A single `event_store` table with a `stream_type` discriminator is chosen over separate tables per aggregate. This simplifies infrastructure (one table to partition, backup, and replicate) and enables cross-aggregate temporal queries. At very high scale (>1 billion events), table partitioning by `occurred_at` keeps query performance stable.

2. **Reference data is NOT event-sourced:** Airports, terminals, stands, gates, airlines, and aircraft types change infrequently and do not require temporal reconstruction. They use standard mutable tables with `updated_at` timestamps. Only operational data (flights, assignments, milestones, turnarounds, measurements) flows through the event store.

3. **Read models are explicitly separate tables:** Rather than using database views, read models are physical tables updated by event projectors. This gives full control over indexing, denormalization, and query performance for real-time dashboards that refresh every 5-15 seconds.

4. **Snapshots prevent replay explosion:** For aggregates with many events (a busy flight might accumulate 50+ events in a day), periodic snapshots capture the current state so that reconstruction starts from the last snapshot rather than replaying from event #1. Snapshots are taken every N events (configurable, typically 20-50).

5. **Event metadata enables correlation:** The `metadata` JSONB column carries `correlation_id` (linking events triggered by the same external input, e.g., an AIDX message that updates multiple flights) and `causation_id` (linking an event to the event that caused it). This is essential for debugging cascading operational changes.

6. **Optimistic concurrency via stream versioning:** The `UNIQUE (stream_id, event_version)` constraint prevents concurrent writes to the same aggregate from producing inconsistent state. If two processes try to update the same flight simultaneously, one will fail with a uniqueness violation and must retry after re-reading the current state.

7. **AIDX/SSM messages map directly to events:** Incoming AIDX XML messages are parsed and persisted as events with the original message content available in the payload. This means the event store doubles as a persistent message archive, eliminating the need for separate message logging infrastructure.
