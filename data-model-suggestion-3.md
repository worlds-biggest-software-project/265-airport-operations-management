# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Airport Operations Management · Created: 2026-05-22

## Philosophy

This model uses a reduced number of relational tables for the core domain entities (flights, stands, gates, turnarounds) while pushing variable, jurisdiction-specific, and rapidly evolving data into JSONB columns. The core schema is stable and enforced by foreign keys, but each entity carries a `details` or `attributes` JSONB column that absorbs domain-specific fields without schema migrations.

The rationale is practical: airport operations platforms serve airports across many jurisdictions, each with different regulatory requirements, ground handling conventions, and data exchange formats. A European A-CDM airport needs 16+ milestone timestamps. A US airport uses FAA EDCT (Expect Departure Clearance Time) instead. An Asian hub may track different turnaround task types. Rather than adding nullable columns for every jurisdiction's requirements, the JSONB approach lets each deployment carry its own field set, queryable via PostgreSQL's JSONB operators and indexable with GIN indexes.

This architecture is commonly used in modern SaaS products (Stripe, Shopify) where the core data model is well-defined but extensions are frequent and unpredictable. It trades some type safety and referential integrity on the JSONB fields for dramatically faster iteration speed and lower migration risk. For an open-source airport platform that must serve airports of very different sizes and regulatory environments, this flexibility is a strategic advantage.

**Best for:** Rapid MVP development, multi-region deployments with varying regulatory requirements, teams prioritizing development speed over schema rigidity.

**Trade-offs:**
- (+) Fewer tables (~25) means simpler schema management and faster onboarding
- (+) Jurisdiction-specific fields do not require schema migrations
- (+) JSONB fields are fully queryable and indexable (GIN indexes)
- (+) Easy to add new data points from AIDX/SSIM without altering table structure
- (+) Natural fit for storing raw AIDX/SSIM message payloads alongside parsed fields
- (-) No foreign key enforcement within JSONB — referential integrity is application-level
- (-) JSONB field names are not enforced by the database — typos and inconsistencies possible
- (-) Complex JSONB queries can be harder to optimize than flat column queries
- (-) Schema documentation must compensate for the lack of DDL-level field definitions
- (-) Large JSONB documents increase storage and TOAST overhead

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IATA AIDX | Core AIDX fields (flight ID, direction, times) are relational columns; the full 180-element AIDX data set overflows into `flights.aidx_data` JSONB |
| IATA SSIM | SSIM record fields beyond the core set are stored in `flights.ssim_data` JSONB; original message preserved |
| A-CDM / EUROCONTROL | Milestone timestamps stored in `flights.milestones` JSONB object; supports both European A-CDM and FAA EDCT schemes in the same column |
| ACRIS Semantic Model | Checkpoint queue measurements stored with core fields relational and sensor-specific metadata in JSONB |
| AIXM 5.1 | Stand and gate geometry stored in `infrastructure.geometry` JSONB (GeoJSON format), upgradeable to PostGIS |
| ICAO Annex 14 | Stand constraints stored in `stands.constraints` JSONB array |
| ISO 3166 | Country codes remain relational VARCHAR columns for indexing efficiency |

---

## Core Tables

```sql
-- ============================================================
-- TENANTS & AIRPORTS
-- ============================================================

CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(200) NOT NULL,
    tenant_type     VARCHAR(50) NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example:
    -- {
    --   "timezone": "Europe/London",
    --   "acdm_enabled": true,
    --   "acdm_variant": "eurocontrol",  -- or "faa_edct"
    --   "turnaround_task_types": ["deboarding", "cleaning", "catering", ...],
    --   "delay_code_set": "iata_standard",
    --   "regulatory_framework": "easa",  -- or "faa", "caac"
    --   "custom_fields": { "flights": [...], "stands": [...] }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE airports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    iata_code       CHAR(3) NOT NULL,
    icao_code       CHAR(4) NOT NULL,
    name            VARCHAR(300) NOT NULL,
    country_code    CHAR(2) NOT NULL,
    timezone        VARCHAR(50) NOT NULL,
    location        JSONB,
    -- location example:
    -- {
    --   "latitude": 51.4700,
    --   "longitude": -0.4543,
    --   "elevation_ft": 83,
    --   "geojson": { "type": "Point", "coordinates": [-0.4543, 51.4700] }
    -- }
    config          JSONB NOT NULL DEFAULT '{}',
    -- airport-specific configuration overrides
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, iata_code)
);
```

---

## Infrastructure Tables

```sql
-- ============================================================
-- INFRASTRUCTURE (terminals, stands, gates — unified approach)
-- ============================================================

CREATE TABLE terminals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    code            VARCHAR(10) NOT NULL,
    name            VARCHAR(200) NOT NULL,
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- attributes example:
    -- {
    --   "is_international": true,
    --   "pier_codes": ["A", "B", "C"],
    --   "floor_count": 4,
    --   "passenger_capacity": 25000
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, code)
);

CREATE TABLE stands (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    terminal_id     UUID REFERENCES terminals(id),
    code            VARCHAR(20) NOT NULL,
    stand_type      VARCHAR(30) NOT NULL,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    
    -- Core physical constraints (relational for fast filtering)
    max_wingspan_m  NUMERIC(5,2),
    max_icao_cat    CHAR(1),
    has_jetbridge   BOOLEAN NOT NULL DEFAULT FALSE,
    
    -- Extended attributes and constraints in JSONB
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- attributes example:
    -- {
    --   "has_gpu": true,
    --   "has_pca": true,
    --   "surface_type": "concrete",
    --   "max_length_m": 65.0,
    --   "apron": "East",
    --   "geometry": {
    --     "type": "Polygon",
    --     "coordinates": [[[...], ...]]
    --   },
    --   "blocked_stands": [
    --     { "stand_code": "502", "when_icao_cat_gte": "E", "type": "full_block" }
    --   ],
    --   "airline_preferences": [
    --     { "airline_iata": "BA", "priority": 1 },
    --     { "airline_iata": "VS", "priority": 2 }
    --   ],
    --   "maintenance_windows": [
    --     { "day_of_week": 3, "from": "02:00", "to": "06:00", "reason": "scheduled" }
    --   ]
    -- }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, code)
);

CREATE INDEX idx_stands_airport ON stands(airport_id);
CREATE INDEX idx_stands_attributes ON stands USING gin(attributes);

CREATE TABLE gates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    terminal_id     UUID NOT NULL REFERENCES terminals(id),
    stand_id        UUID REFERENCES stands(id),
    code            VARCHAR(20) NOT NULL,
    gate_type       VARCHAR(30) NOT NULL,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    attributes      JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, code)
);
```

---

## Flight Management

```sql
-- ============================================================
-- FLIGHTS (core relational + JSONB extensions)
-- ============================================================

CREATE TABLE airlines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    iata_code       CHAR(2) NOT NULL UNIQUE,
    icao_code       CHAR(3),
    name            VARCHAR(300) NOT NULL,
    country_code    CHAR(2),
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- { "alliance": "oneworld", "handling_codes": {...} }
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE flights (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL REFERENCES tenants(id),
    airport_id          UUID NOT NULL REFERENCES airports(id),
    
    -- Core identification (always relational — most-queried fields)
    airline_id          UUID NOT NULL REFERENCES airlines(id),
    flight_number       VARCHAR(10) NOT NULL,
    direction           CHAR(1) NOT NULL CHECK (direction IN ('A', 'D')),
    scheduled_date      DATE NOT NULL,
    flight_status       VARCHAR(30) NOT NULL DEFAULT 'scheduled',
    
    -- Core times (relational for indexing and range queries)
    scheduled_time      TIMESTAMPTZ NOT NULL,
    estimated_time      TIMESTAMPTZ,
    actual_time         TIMESTAMPTZ,
    
    -- Core assignments (relational for FK enforcement)
    terminal_id         UUID REFERENCES terminals(id),
    stand_id            UUID REFERENCES stands(id),
    gate_id             UUID REFERENCES gates(id),
    linked_flight_id    UUID REFERENCES flights(id),
    
    -- Routing
    origin_iata         CHAR(3),
    destination_iata    CHAR(3),
    
    -- Aircraft (core fields relational)
    aircraft_type_iata  CHAR(3),
    aircraft_registration VARCHAR(20),
    
    -- ============================================================
    -- JSONB EXTENSION COLUMNS
    -- ============================================================
    
    -- A-CDM milestones (flexible: supports EUROCONTROL, FAA, or custom schemes)
    milestones          JSONB NOT NULL DEFAULT '{}',
    -- EUROCONTROL A-CDM example:
    -- {
    --   "tobt": "2026-06-15T07:15:00Z",
    --   "tobt_source": "swissport",
    --   "tobt_revision": 3,
    --   "tsat": "2026-06-15T07:20:00Z",
    --   "ttot": "2026-06-15T07:35:00Z",
    --   "ctot": "2026-06-15T07:40:00Z",
    --   "ctot_source": "eurocontrol_nm",
    --   "aobt": "2026-06-15T07:22:00Z",
    --   "atot": "2026-06-15T07:38:00Z",
    --   "aldt": "2026-06-15T06:28:00Z",
    --   "aibt": "2026-06-15T06:35:00Z",
    --   "boarding_start": "2026-06-15T06:50:00Z",
    --   "boarding_end": "2026-06-15T07:10:00Z",
    --   "doors_closed": "2026-06-15T07:12:00Z"
    -- }
    --
    -- FAA EDCT example:
    -- {
    --   "edct": "2026-06-15T07:40:00Z",
    --   "edct_source": "faa_tfms",
    --   "wheels_off": "2026-06-15T07:38:00Z",
    --   "wheels_on": "2026-06-15T06:28:00Z"
    -- }
    
    -- Passenger and load data
    pax_data            JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "booked": 187,
    --   "checked_in": 172,
    --   "boarded": 168,
    --   "transfer": 23,
    --   "infants": 4,
    --   "wchr": 2,
    --   "unaccompanied_minors": 1,
    --   "bags_loaded": 210,
    --   "cargo_kg": 1250.5,
    --   "mail_kg": 45.0
    -- }
    
    -- Delay information (array of delay records)
    delays              JSONB NOT NULL DEFAULT '[]',
    -- [
    --   { "code": "81", "subcode": "00", "minutes": 25, "reason": "ATFM regulation", "reported_by": "atc", "reported_at": "2026-06-15T06:10:00Z" },
    --   { "code": "93", "subcode": "00", "minutes": 10, "reason": "Crew late from inbound", "reported_by": "airline", "reported_at": "2026-06-15T06:45:00Z" }
    -- ]
    
    -- Additional operational data
    operational_data    JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "via_stations": ["CDG"],
    --   "service_type": "J",
    --   "suffix": null,
    --   "codeshares": [{"airline": "AA", "flight_number": "6100"}],
    --   "aircraft_config": "C32W28Y120",
    --   "fuel_kg": 18500,
    --   "deicing_required": false,
    --   "slot_type": "historic",
    --   "handling_agent": "swissport"
    -- }
    
    -- Raw AIDX/SSIM message data (preserved for audit and replay)
    source_messages     JSONB NOT NULL DEFAULT '[]',
    -- [
    --   { "format": "AIDX", "received_at": "...", "message_id": "...", "raw": "..." }
    -- ]
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_flights_airport_date ON flights(airport_id, scheduled_date);
CREATE INDEX idx_flights_airline ON flights(airline_id);
CREATE INDEX idx_flights_status ON flights(flight_status);
CREATE INDEX idx_flights_stand ON flights(stand_id);
CREATE INDEX idx_flights_gate ON flights(gate_id);
CREATE INDEX idx_flights_tenant_date ON flights(tenant_id, scheduled_date);

-- GIN index on milestones for JSONB key lookups
CREATE INDEX idx_flights_milestones ON flights USING gin(milestones);

-- GIN index on delays for delay code queries
CREATE INDEX idx_flights_delays ON flights USING gin(delays);

-- Partial index for operational queries: flights with TOBT set but no AOBT
CREATE INDEX idx_flights_pending_departure ON flights((milestones->>'tobt'))
    WHERE milestones ? 'tobt' AND NOT milestones ? 'aobt';
```

---

## Ground Handling and Turnaround

```sql
-- ============================================================
-- GROUND HANDLING & TURNAROUND
-- ============================================================

CREATE TABLE ground_handlers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(300) NOT NULL,
    iata_code       VARCHAR(10),
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- { "licence_number": "...", "services": ["ramp", "passenger", "baggage"] }
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE turnarounds (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    flight_id       UUID NOT NULL REFERENCES flights(id),
    handler_id      UUID REFERENCES ground_handlers(id),
    stand_id        UUID REFERENCES stands(id),
    
    planned_start   TIMESTAMPTZ NOT NULL,
    planned_end     TIMESTAMPTZ NOT NULL,
    actual_start    TIMESTAMPTZ,
    actual_end      TIMESTAMPTZ,
    
    status          VARCHAR(30) NOT NULL DEFAULT 'planned',
    at_risk         BOOLEAN NOT NULL DEFAULT FALSE,
    
    -- All task details in JSONB (flexible per airport/handler)
    tasks           JSONB NOT NULL DEFAULT '[]',
    -- [
    --   {
    --     "task_type": "deboarding",
    --     "sequence": 1,
    --     "planned_start": "2026-06-15T06:40:00Z",
    --     "planned_end": "2026-06-15T06:55:00Z",
    --     "actual_start": "2026-06-15T06:42:00Z",
    --     "actual_end": "2026-06-15T06:58:00Z",
    --     "status": "completed",
    --     "crew_team": "Team Alpha",
    --     "resource": "stairs-04",
    --     "notes": null
    --   },
    --   {
    --     "task_type": "fueling",
    --     "sequence": 3,
    --     "planned_start": "2026-06-15T06:50:00Z",
    --     "planned_end": "2026-06-15T07:10:00Z",
    --     "actual_start": null,
    --     "actual_end": null,
    --     "status": "pending",
    --     "crew_team": null,
    --     "resource": "bowser-12",
    --     "fuel_type": "JET-A1",
    --     "fuel_quantity_litres": 22000
    --   }
    -- ]
    
    -- Summary metrics (denormalized from tasks for dashboard queries)
    total_tasks     INTEGER GENERATED ALWAYS AS (jsonb_array_length(tasks)) STORED,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_turnarounds_flight ON turnarounds(flight_id);
CREATE INDEX idx_turnarounds_status ON turnarounds(status);
CREATE INDEX idx_turnarounds_at_risk ON turnarounds(at_risk) WHERE at_risk = TRUE;
CREATE INDEX idx_turnarounds_tasks ON turnarounds USING gin(tasks);
```

---

## Resource Management

```sql
-- ============================================================
-- RESOURCE MANAGEMENT (unified resource table)
-- ============================================================

CREATE TABLE resources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    
    resource_category VARCHAR(50) NOT NULL,
    -- 'vehicle', 'equipment', 'facility', 'checkin_desk', 'baggage_belt'
    
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(200),
    status          VARCHAR(30) NOT NULL DEFAULT 'available',
    
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- For checkin_desk:
    -- { "terminal": "T5", "desk_number": "A23", "desk_type": "bag_drop" }
    -- For baggage_belt:
    -- { "terminal": "T5", "belt_number": "7", "belt_type": "reclaim" }
    -- For vehicle:
    -- { "vehicle_type": "pushback_tug", "registration": "APV-042", "fuel_type": "electric" }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);

CREATE INDEX idx_resources_airport ON resources(airport_id);
CREATE INDEX idx_resources_category ON resources(resource_category);
CREATE INDEX idx_resources_attributes ON resources USING gin(attributes);

CREATE TABLE resource_allocations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    resource_id     UUID NOT NULL REFERENCES resources(id),
    flight_id       UUID REFERENCES flights(id),
    
    allocated_from  TIMESTAMPTZ NOT NULL,
    allocated_to    TIMESTAMPTZ NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'planned',
    
    details         JSONB NOT NULL DEFAULT '{}',
    -- { "allocated_by": "auto_optimizer", "notes": "...", "airline_iata": "BA" }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_res_alloc_resource_time ON resource_allocations(resource_id, allocated_from, allocated_to);
CREATE INDEX idx_res_alloc_flight ON resource_allocations(flight_id);
```

---

## Crew Management

```sql
-- ============================================================
-- CREW MANAGEMENT
-- ============================================================

CREATE TABLE crew_members (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    handler_id      UUID REFERENCES ground_handlers(id),
    employee_number VARCHAR(50) NOT NULL,
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    role            VARCHAR(50) NOT NULL,
    
    qualifications  JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "certifications": ["airside_driving", "dangerous_goods", "pushback_cat_c"],
    --   "expiry_dates": { "airside_driving": "2027-03-15", "dangerous_goods": "2026-11-30" },
    --   "languages": ["en", "fr"],
    --   "max_aircraft_cat": "E"
    -- }
    
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, employee_number)
);

CREATE TABLE crew_shifts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    member_id       UUID NOT NULL REFERENCES crew_members(id),
    shift_date      DATE NOT NULL,
    start_time      TIMESTAMPTZ NOT NULL,
    end_time        TIMESTAMPTZ NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'scheduled',
    
    details         JSONB NOT NULL DEFAULT '{}',
    -- { "break_minutes": 30, "team": "Alpha", "zone": "East Apron", "checked_in_at": "..." }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_crew_shifts_member_date ON crew_shifts(member_id, shift_date);
```

---

## Passenger Flow

```sql
-- ============================================================
-- PASSENGER FLOW & QUEUE MEASUREMENT
-- ============================================================

CREATE TABLE checkpoints (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    terminal_id     UUID NOT NULL REFERENCES terminals(id),
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(200) NOT NULL,
    checkpoint_type VARCHAR(50) NOT NULL,
    
    config          JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "lane_count": 8,
    --   "queue_types": ["standard", "fast_track", "crew"],
    --   "measurement_devices": [
    --     { "device_id": "bt-001", "type": "bluetooth_sensor", "position": "entry" },
    --     { "device_id": "cam-002", "type": "camera", "position": "queue_line" }
    --   ]
    -- }
    
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, code)
);

CREATE TABLE queue_measurements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    checkpoint_id   UUID NOT NULL REFERENCES checkpoints(id),
    measured_at     TIMESTAMPTZ NOT NULL,
    
    -- Core metrics (relational for time-series queries)
    queue_length    INTEGER,
    wait_time_sec   INTEGER,
    throughput_ppm  NUMERIC(6,2),
    
    -- Extended measurement data
    details         JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "queue_type": "standard",
    --   "device_id": "bt-001",
    --   "lanes_open": 6,
    --   "confidence": 0.92
    -- }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (measured_at);

-- Create monthly partitions
-- CREATE TABLE queue_measurements_2026_06 PARTITION OF queue_measurements
--     FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');

CREATE INDEX idx_queue_meas_checkpoint_time ON queue_measurements(checkpoint_id, measured_at);
```

---

## Users, RBAC, and Audit

```sql
-- ============================================================
-- USERS & RBAC
-- ============================================================

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           VARCHAR(320) NOT NULL UNIQUE,
    display_name    VARCHAR(200) NOT NULL,
    auth_provider   VARCHAR(50) NOT NULL DEFAULT 'local',
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    
    profile         JSONB NOT NULL DEFAULT '{}',
    -- { "phone": "...", "department": "ops", "preferred_language": "en" }
    
    last_login      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(100) NOT NULL,
    permissions     TEXT[] NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_roles (
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    airport_id      UUID REFERENCES airports(id),
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, role_id)
);

-- ============================================================
-- AUDIT LOG
-- ============================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(50) NOT NULL,
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       UUID NOT NULL,
    changes         JSONB,
    -- { "old": { "stand_id": "..." }, "new": { "stand_id": "..." } }
    context         JSONB NOT NULL DEFAULT '{}',
    -- { "ip_address": "...", "source": "api", "correlation_id": "..." }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_tenant_time ON audit_log(tenant_id, created_at);

-- ============================================================
-- NOTIFICATIONS
-- ============================================================

CREATE TABLE notification_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(200) NOT NULL,
    event_type      VARCHAR(100) NOT NULL,
    config          JSONB NOT NULL,
    -- {
    --   "condition": { "delay_minutes_gte": 15 },
    --   "channels": ["email", "push"],
    --   "recipients": { "roles": ["ops_manager"], "users": ["..."] }
    -- }
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Example Queries

### Query milestones across different A-CDM variants

```sql
-- Works for both EUROCONTROL (tobt/tsat) and FAA (edct) airports
SELECT
    f.flight_number,
    f.scheduled_time,
    f.milestones->>'tobt' AS tobt,
    f.milestones->>'tsat' AS tsat,
    f.milestones->>'edct' AS edct,  -- FAA airports
    f.milestones->>'aobt' AS aobt,
    f.flight_status
FROM flights f
WHERE f.airport_id = $1
  AND f.scheduled_date = '2026-06-15'
  AND f.direction = 'D'
  AND f.milestones ? 'tobt'        -- only flights with TOBT set
  AND NOT f.milestones ? 'aobt'    -- that haven't pushed back yet
ORDER BY (f.milestones->>'tobt')::timestamptz;
```

### Query turnaround tasks by type

```sql
-- Find all turnarounds where fueling is delayed
SELECT
    t.id,
    f.flight_number,
    t.stand_id,
    task->>'task_type' AS task_type,
    task->>'status' AS task_status,
    task->>'planned_end' AS planned_end,
    task->>'actual_start' AS actual_start
FROM turnarounds t
JOIN flights f ON f.id = t.flight_id
CROSS JOIN LATERAL jsonb_array_elements(t.tasks) AS task
WHERE t.tenant_id = $1
  AND t.status = 'in_progress'
  AND task->>'task_type' = 'fueling'
  AND task->>'status' = 'delayed';
```

### Query stand constraints from JSONB

```sql
-- Find stands that can accommodate a specific aircraft
SELECT s.code, s.max_wingspan_m, s.max_icao_cat, s.attributes
FROM stands s
WHERE s.airport_id = $1
  AND s.active = TRUE
  AND s.max_icao_cat >= 'D'
  AND NOT EXISTS (
      -- Exclude stands blocked by adjacent occupancy
      SELECT 1 FROM jsonb_array_elements(s.attributes->'blocked_stands') AS bs
      WHERE (bs->>'stand_code') IN (
          SELECT st.code FROM stands st
          JOIN resource_allocations ra ON ra.resource_id = st.id
          WHERE ra.allocated_from <= $2 AND ra.allocated_to >= $3
      )
  );
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenants & Airports | 2 | tenants, airports |
| Infrastructure | 3 | terminals, stands, gates |
| Flight Management | 2 | airlines, flights (milestones, delays, pax data all in JSONB) |
| Ground Handling | 2 | ground_handlers, turnarounds (tasks in JSONB) |
| Resources | 2 | resources (unified), resource_allocations |
| Crew | 2 | crew_members, crew_shifts |
| Passenger Flow | 2 | checkpoints, queue_measurements |
| Users & RBAC | 3 | users, roles, user_roles |
| Audit & Notifications | 2 | audit_log, notification_rules |
| **Total** | **20** | |

---

## Key Design Decisions

1. **Milestones as JSONB, not columns:** A-CDM milestones vary by regulatory framework (EUROCONTROL uses TOBT/TSAT/TTOT/CTOT; FAA uses EDCT; some airports add custom milestones). Storing them as a JSONB object means a single schema works for European, American, and Asian airports without nullable columns or conditional logic. The GIN index ensures milestone queries remain fast.

2. **Turnaround tasks as JSONB array:** Different airports and ground handlers have different turnaround task catalogs. Some include deicing, others do not. Some split "cleaning" into "cabin clean" and "galley clean." By storing tasks as a JSONB array within the turnaround row, the task catalog is fully flexible without a junction table. The trade-off is that individual task queries require `jsonb_array_elements()` lateral joins.

3. **Unified resource table:** Check-in desks, baggage belts, vehicles, and equipment are all stored in a single `resources` table with a `resource_category` discriminator and a `attributes` JSONB column for category-specific fields. This avoids the proliferation of resource-type tables (4+ in the normalized model) while keeping allocation logic uniform.

4. **Delay records as JSONB array:** A flight can have multiple delay codes (first delay due to ATFM, second due to crew). These are stored as a JSON array in the `delays` column rather than a separate table. This keeps the common query "show me all info about this flight" as a single-row fetch.

5. **Source message preservation:** Raw AIDX/SSIM messages are stored in `flights.source_messages` JSONB. This provides an audit trail of the original data as received, supporting both regulatory compliance and replay/debugging without a separate message archive.

6. **Tenant configuration drives schema behavior:** The `tenants.config` JSONB column defines which A-CDM variant, delay code set, and turnaround task types apply to each tenant. Application code reads this configuration to validate and interpret the JSONB fields in operational tables, providing jurisdiction-specific behavior without jurisdiction-specific schema.

7. **Partitioned time-series tables:** `queue_measurements` and `audit_log` are partitioned by time range for efficient storage management and fast time-range queries. Older partitions can be archived or dropped without affecting operational data.
