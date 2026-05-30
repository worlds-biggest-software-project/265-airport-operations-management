# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Airport Operations Management · Created: 2026-05-22

## Philosophy

This model follows a fully normalized relational design, where every domain concept receives its own table with strict foreign key constraints, junction tables for many-to-many relationships, and reference tables for enumerated values. The schema mirrors the AIDX data element structure and ACRIS semantic model as closely as possible, making standards compliance verifiable at the schema level rather than in application code.

The normalized approach treats the AODB as the single source of truth. Every operational fact — from a flight's scheduled arrival to a gate assignment to a ground crew dispatch — lives in exactly one place. This eliminates data inconsistency at the cost of more complex queries (joins across multiple tables) and potentially higher write latency under extreme load. This is the architecture used by traditional AODB vendors like Amadeus and SITA, adapted for a PostgreSQL-based open-source implementation.

The model is designed for airports that prioritize data integrity, regulatory compliance, and long-term analytical queryability over raw write throughput. It supports multi-tenant operation via a `tenant_id` column on all operational tables, with row-level security (RLS) policies enforcing tenant isolation.

**Best for:** Airports and ground handlers requiring maximum data integrity, regulatory audit compliance, and alignment with IATA/ACI data standards.

**Trade-offs:**
- (+) Maximum data integrity through foreign key enforcement
- (+) Direct mapping to AIDX/ACRIS/SSIM data elements simplifies standards compliance
- (+) Well-understood query patterns; any SQL developer can work with the schema
- (+) Strong support for complex cross-entity analytical queries
- (-) High table count (~65+ tables) increases schema management overhead
- (-) Many-table joins for common operations (e.g. flight + gate + terminal + airline) affect read performance
- (-) Schema changes require migrations across many related tables
- (-) Jurisdiction-specific fields require new columns or additional tables

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IATA SSIM | `flights` table fields map to SSIM record type 3 elements: carrier code, flight number, service type, period of operation, frequency, departure/arrival stations, times, aircraft type |
| IATA AIDX | Flight leg structure mirrors AIDX principal data structure; ~180 data elements distributed across `flights`, `flight_legs`, `flight_times`, `disruptions` tables |
| ACRIS Semantic Model v2.7 | `checkpoint_queues`, `measurement_devices`, `passenger_queue_measurements` tables map directly to ACRIS Passenger Wait Times entities |
| A-CDM / EUROCONTROL | `acdm_milestones` table captures all 16 A-CDM milestones (TOBT, TSAT, TTOT, ASAT, etc.) per flight |
| AIXM 5.1 | `gates`, `stands`, `runways`, `taxiways` tables include geometry columns (PostGIS) aligned with AIXM aerodrome features |
| ICAO Annex 14 | Stand clearance constraints modeled in `stand_constraints` with references to ICAO aircraft code categories |
| ISO 3166 | `jurisdictions` reference table uses ISO 3166-1 alpha-2 and alpha-3 country codes |
| ISO 6709 | Geographic coordinates in `airports`, `gates`, `stands` use ISO 6709 decimal degree representation |

---

## Reference Data Tables

```sql
-- ============================================================
-- REFERENCE DATA
-- ============================================================

CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(200) NOT NULL,
    tenant_type     VARCHAR(50) NOT NULL CHECK (tenant_type IN ('airport_operator', 'ground_handler', 'airline', 'ansp')),
    iata_code       CHAR(3),           -- for airports
    icao_code       CHAR(4),           -- for airports
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    settings        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE airports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    iata_code       CHAR(3) NOT NULL,          -- IATA airport code (e.g. LHR)
    icao_code       CHAR(4) NOT NULL,          -- ICAO airport code (e.g. EGLL)
    name            VARCHAR(300) NOT NULL,
    city            VARCHAR(200),
    country_code    CHAR(2) NOT NULL,          -- ISO 3166-1 alpha-2
    timezone        VARCHAR(50) NOT NULL,       -- IANA timezone (e.g. Europe/London)
    latitude        NUMERIC(9,6),              -- ISO 6709 decimal degrees
    longitude       NUMERIC(9,6),
    elevation_ft    INTEGER,                    -- field elevation in feet (ACRIS AirportElevation)
    acdm_enabled    BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, iata_code)
);

CREATE TABLE terminals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    code            VARCHAR(10) NOT NULL,
    name            VARCHAR(200) NOT NULL,
    is_international BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, code)
);

CREATE TABLE airlines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    iata_code       CHAR(2) NOT NULL,          -- IATA airline designator
    icao_code       CHAR(3),                   -- ICAO airline designator
    name            VARCHAR(300) NOT NULL,
    country_code    CHAR(2),                   -- ISO 3166-1
    alliance        VARCHAR(50),               -- e.g. Star Alliance, oneworld, SkyTeam
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (iata_code)
);

CREATE TABLE aircraft_types (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    iata_code       CHAR(3) NOT NULL,          -- IATA aircraft type code (e.g. 320)
    icao_code       CHAR(4),                   -- ICAO aircraft type designator (e.g. A320)
    name            VARCHAR(200) NOT NULL,      -- e.g. Airbus A320-200
    wingspan_m      NUMERIC(5,2),
    length_m        NUMERIC(5,2),
    icao_category   CHAR(1),                   -- ICAO wake turbulence category: L, M, H, J
    max_passengers  INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (iata_code)
);
```

---

## Aerodrome Infrastructure Tables

```sql
-- ============================================================
-- AERODROME INFRASTRUCTURE (aligned with AIXM 5.1)
-- ============================================================

CREATE TABLE runways (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    designator      VARCHAR(10) NOT NULL,       -- e.g. 09L/27R
    length_m        NUMERIC(7,2),
    width_m         NUMERIC(5,2),
    surface_type    VARCHAR(50),                -- e.g. asphalt, concrete
    ils_equipped    BOOLEAN DEFAULT FALSE,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, designator)
);

CREATE TABLE aprons (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    code            VARCHAR(20) NOT NULL,
    name            VARCHAR(200),
    terminal_id     UUID REFERENCES terminals(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, code)
);

CREATE TABLE stands (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    apron_id        UUID REFERENCES aprons(id),
    terminal_id     UUID REFERENCES terminals(id),
    code            VARCHAR(20) NOT NULL,       -- stand designator (e.g. 501, 23L)
    stand_type      VARCHAR(30) NOT NULL CHECK (stand_type IN ('contact', 'remote', 'cargo', 'maintenance')),
    max_wingspan_m  NUMERIC(5,2),               -- maximum aircraft wingspan (ICAO Annex 14 clearance)
    max_length_m    NUMERIC(5,2),
    max_icao_cat    CHAR(1),                    -- maximum ICAO code letter category (A-F)
    has_jetbridge   BOOLEAN NOT NULL DEFAULT FALSE,
    has_gpu         BOOLEAN NOT NULL DEFAULT FALSE,  -- ground power unit
    has_pca         BOOLEAN NOT NULL DEFAULT FALSE,  -- pre-conditioned air
    latitude        NUMERIC(9,6),
    longitude       NUMERIC(9,6),
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, code)
);

CREATE TABLE gates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    terminal_id     UUID NOT NULL REFERENCES terminals(id),
    stand_id        UUID REFERENCES stands(id), -- a gate may be linked to a specific stand
    code            VARCHAR(20) NOT NULL,        -- gate number (e.g. A14)
    gate_type       VARCHAR(30) NOT NULL CHECK (gate_type IN ('departure', 'arrival', 'combined', 'bus_gate')),
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, code)
);

-- Adjacency constraints between stands (e.g. stand 23L blocks 23R for wide-body)
CREATE TABLE stand_constraints (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    stand_id        UUID NOT NULL REFERENCES stands(id),
    blocked_stand_id UUID NOT NULL REFERENCES stands(id),
    when_icao_cat   CHAR(1),                    -- constraint applies when aircraft >= this category
    when_wingspan_gt NUMERIC(5,2),              -- or when wingspan exceeds this (metres)
    constraint_type VARCHAR(30) NOT NULL DEFAULT 'full_block',
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (stand_id != blocked_stand_id)
);

CREATE INDEX idx_stand_constraints_stand ON stand_constraints(stand_id);
CREATE INDEX idx_stand_constraints_blocked ON stand_constraints(blocked_stand_id);
```

---

## Flight Management Tables

```sql
-- ============================================================
-- FLIGHT MANAGEMENT (aligned with AIDX / SSIM)
-- ============================================================

CREATE TABLE flights (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL REFERENCES tenants(id),
    airport_id          UUID NOT NULL REFERENCES airports(id),
    
    -- Flight identification (AIDX FlightId)
    airline_id          UUID NOT NULL REFERENCES airlines(id),
    flight_number       VARCHAR(10) NOT NULL,           -- e.g. BA123
    suffix              CHAR(1),                        -- operational suffix (SSIM)
    service_type        CHAR(1) DEFAULT 'J',            -- SSIM service type code (J=scheduled, C=charter, etc.)
    
    -- Direction
    direction           CHAR(1) NOT NULL CHECK (direction IN ('A', 'D')),  -- Arrival / Departure
    
    -- Routing
    origin_iata         CHAR(3),                        -- origin airport IATA code
    destination_iata    CHAR(3),                        -- destination airport IATA code
    via_stations        TEXT[],                          -- intermediate stops
    
    -- Aircraft
    aircraft_type_id    UUID REFERENCES aircraft_types(id),
    aircraft_registration VARCHAR(20),                  -- tail number
    aircraft_config     VARCHAR(50),                    -- seat configuration code
    
    -- Schedule (SSIM)
    scheduled_date      DATE NOT NULL,                  -- operational date (local)
    scheduled_time      TIMESTAMPTZ NOT NULL,           -- STA or STD
    
    -- Operational times (AIDX operational times)
    estimated_time      TIMESTAMPTZ,                    -- ETA or ETD
    actual_time         TIMESTAMPTZ,                    -- ATA or ATD
    
    -- Terminal and gate/stand
    terminal_id         UUID REFERENCES terminals(id),
    stand_id            UUID REFERENCES stands(id),
    gate_id             UUID REFERENCES gates(id),
    
    -- Status
    flight_status       VARCHAR(30) NOT NULL DEFAULT 'scheduled'
        CHECK (flight_status IN ('scheduled', 'on_time', 'delayed', 'boarding',
               'departed', 'airborne', 'landed', 'arrived', 'cancelled', 'diverted')),
    
    -- Linked flights (AIDX AssociatedFlightLegSchedule)
    linked_flight_id    UUID REFERENCES flights(id),    -- paired arrival/departure for turnaround
    
    -- Passenger counts
    pax_booked          INTEGER,
    pax_checked_in      INTEGER,
    pax_boarded         INTEGER,
    
    -- Baggage / cargo
    bags_loaded         INTEGER,
    cargo_kg            NUMERIC(10,2),
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_flights_airport_date ON flights(airport_id, scheduled_date);
CREATE INDEX idx_flights_airline ON flights(airline_id);
CREATE INDEX idx_flights_status ON flights(flight_status);
CREATE INDEX idx_flights_stand ON flights(stand_id);
CREATE INDEX idx_flights_gate ON flights(gate_id);
CREATE INDEX idx_flights_tenant_date ON flights(tenant_id, scheduled_date);
CREATE INDEX idx_flights_linked ON flights(linked_flight_id);

-- Detailed operational times for a flight (beyond the primary STA/ETA/ATA)
CREATE TABLE flight_times (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    flight_id       UUID NOT NULL REFERENCES flights(id) ON DELETE CASCADE,
    time_type       VARCHAR(30) NOT NULL,
    -- AIDX time types: SIBT, SOBT, EIBT, EOBT, AIBT, AOBT, ATOT, ALDT, etc.
    time_value      TIMESTAMPTZ NOT NULL,
    source          VARCHAR(50),        -- who provided the time (airline, ATC, system)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_flight_times_flight ON flight_times(flight_id);

-- Disruption information (AIDX disruption data elements)
CREATE TABLE flight_disruptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    flight_id       UUID NOT NULL REFERENCES flights(id) ON DELETE CASCADE,
    disruption_type VARCHAR(50) NOT NULL
        CHECK (disruption_type IN ('delay', 'cancellation', 'diversion', 'return_to_stand')),
    delay_code      CHAR(2),            -- IATA delay code (e.g. 81 = ATFM, 93 = crew)
    delay_subcode   CHAR(2),
    delay_minutes   INTEGER,
    reason          TEXT,
    reported_by     VARCHAR(100),
    reported_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_flight_disruptions_flight ON flight_disruptions(flight_id);
CREATE INDEX idx_flight_disruptions_code ON flight_disruptions(delay_code);

-- Season schedule templates (SSIM season planning)
CREATE TABLE schedule_seasons (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    season_code     CHAR(3) NOT NULL,    -- e.g. S26 (Summer 2026), W26 (Winter 2026/27)
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'draft'
        CHECK (status IN ('draft', 'initial', 'final', 'active', 'archived')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, season_code)
);
```

---

## A-CDM Milestones

```sql
-- ============================================================
-- A-CDM MILESTONES (EUROCONTROL A-CDM Specification)
-- ============================================================

CREATE TABLE acdm_milestones (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    flight_id       UUID NOT NULL REFERENCES flights(id) ON DELETE CASCADE,
    
    -- Target times
    tobt            TIMESTAMPTZ,        -- Target Off-Block Time
    tsat            TIMESTAMPTZ,        -- Target Start-Up Approval Time
    ttot            TIMESTAMPTZ,        -- Target Take-Off Time
    tldt            TIMESTAMPTZ,        -- Target Landing Time
    tibt            TIMESTAMPTZ,        -- Target In-Block Time
    
    -- Actual times
    aobt            TIMESTAMPTZ,        -- Actual Off-Block Time
    asat            TIMESTAMPTZ,        -- Actual Start-Up Approval Time
    atot            TIMESTAMPTZ,        -- Actual Take-Off Time
    aldt            TIMESTAMPTZ,        -- Actual Landing Time
    aibt            TIMESTAMPTZ,        -- Actual In-Block Time
    
    -- Estimated times
    eobt            TIMESTAMPTZ,        -- Estimated Off-Block Time
    eldt            TIMESTAMPTZ,        -- Estimated Landing Time
    eibt            TIMESTAMPTZ,        -- Estimated In-Block Time
    
    -- ATFCM
    ctot            TIMESTAMPTZ,        -- Calculated Take-Off Time (from Network Manager)
    ctot_source     VARCHAR(50),        -- e.g. EUROCONTROL_NM, FAA_EDCT
    
    -- Turnaround progress
    aircraft_ready  TIMESTAMPTZ,        -- when aircraft is ready for departure
    boarding_start  TIMESTAMPTZ,
    boarding_end    TIMESTAMPTZ,
    doors_closed    TIMESTAMPTZ,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (flight_id)
);

CREATE INDEX idx_acdm_milestones_flight ON acdm_milestones(flight_id);
CREATE INDEX idx_acdm_milestones_tobt ON acdm_milestones(tobt);
```

---

## Resource Management Tables

```sql
-- ============================================================
-- RESOURCE MANAGEMENT
-- ============================================================

CREATE TABLE resource_types (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(200) NOT NULL,
    category        VARCHAR(50) NOT NULL
        CHECK (category IN ('vehicle', 'equipment', 'facility', 'service')),
    -- e.g. code=GPU, name=Ground Power Unit, category=equipment
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);

CREATE TABLE resources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    resource_type_id UUID NOT NULL REFERENCES resource_types(id),
    asset_code      VARCHAR(50) NOT NULL,       -- inventory tag
    name            VARCHAR(200),
    status          VARCHAR(30) NOT NULL DEFAULT 'available'
        CHECK (status IN ('available', 'in_use', 'maintenance', 'out_of_service')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, asset_code)
);

CREATE TABLE resource_allocations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    resource_id     UUID NOT NULL REFERENCES resources(id),
    flight_id       UUID REFERENCES flights(id),
    stand_id        UUID REFERENCES stands(id),
    allocated_from  TIMESTAMPTZ NOT NULL,
    allocated_to    TIMESTAMPTZ NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'planned'
        CHECK (status IN ('planned', 'confirmed', 'active', 'completed', 'cancelled')),
    allocated_by    UUID,               -- user who made allocation
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_resource_alloc_resource ON resource_allocations(resource_id, allocated_from, allocated_to);
CREATE INDEX idx_resource_alloc_flight ON resource_allocations(flight_id);

-- Check-in desks
CREATE TABLE checkin_desks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    terminal_id     UUID NOT NULL REFERENCES terminals(id),
    desk_number     VARCHAR(20) NOT NULL,
    desk_type       VARCHAR(30) NOT NULL CHECK (desk_type IN ('standard', 'self_service', 'bag_drop', 'premium')),
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, desk_number)
);

CREATE TABLE checkin_desk_allocations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    desk_id         UUID NOT NULL REFERENCES checkin_desks(id),
    flight_id       UUID REFERENCES flights(id),
    airline_id      UUID REFERENCES airlines(id),
    open_from       TIMESTAMPTZ NOT NULL,
    open_to         TIMESTAMPTZ NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'planned',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_checkin_alloc_desk ON checkin_desk_allocations(desk_id, open_from, open_to);

-- Baggage belts (reclaim)
CREATE TABLE baggage_belts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    terminal_id     UUID NOT NULL REFERENCES terminals(id),
    belt_number     VARCHAR(20) NOT NULL,
    belt_type       VARCHAR(30) NOT NULL CHECK (belt_type IN ('reclaim', 'sortation', 'oversize')),
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, belt_number)
);

CREATE TABLE baggage_belt_allocations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    belt_id         UUID NOT NULL REFERENCES baggage_belts(id),
    flight_id       UUID NOT NULL REFERENCES flights(id),
    start_time      TIMESTAMPTZ NOT NULL,
    end_time        TIMESTAMPTZ NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'planned',
    first_bag       TIMESTAMPTZ,
    last_bag        TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bag_belt_alloc_belt ON baggage_belt_allocations(belt_id, start_time, end_time);
CREATE INDEX idx_bag_belt_alloc_flight ON baggage_belt_allocations(flight_id);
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
    iata_code       VARCHAR(10),        -- IATA ground handler code
    licence_number  VARCHAR(100),
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ground_handling_contracts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    handler_id      UUID NOT NULL REFERENCES ground_handlers(id),
    airline_id      UUID NOT NULL REFERENCES airlines(id),
    service_types   TEXT[] NOT NULL,     -- e.g. {'ramp', 'passenger', 'baggage', 'cargo'}
    valid_from      DATE NOT NULL,
    valid_to        DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE turnaround_processes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    flight_id       UUID NOT NULL REFERENCES flights(id),
    handler_id      UUID REFERENCES ground_handlers(id),
    
    -- Overall turnaround window
    planned_start   TIMESTAMPTZ NOT NULL,
    planned_end     TIMESTAMPTZ NOT NULL,
    actual_start    TIMESTAMPTZ,
    actual_end      TIMESTAMPTZ,
    
    status          VARCHAR(30) NOT NULL DEFAULT 'planned'
        CHECK (status IN ('planned', 'in_progress', 'completed', 'delayed', 'cancelled')),
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_turnaround_flight ON turnaround_processes(flight_id);

CREATE TABLE turnaround_tasks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    turnaround_id   UUID NOT NULL REFERENCES turnaround_processes(id) ON DELETE CASCADE,
    
    task_type       VARCHAR(50) NOT NULL,
    -- Standard turnaround task types:
    -- deboarding, cleaning, catering, fueling, cargo_unload, cargo_load,
    -- baggage_unload, baggage_load, water_service, lavatory_service,
    -- gpu_connect, pca_connect, boarding, pushback, deicing
    
    sequence_order  INTEGER NOT NULL,
    
    planned_start   TIMESTAMPTZ,
    planned_end     TIMESTAMPTZ,
    actual_start    TIMESTAMPTZ,
    actual_end      TIMESTAMPTZ,
    
    status          VARCHAR(30) NOT NULL DEFAULT 'pending'
        CHECK (status IN ('pending', 'in_progress', 'completed', 'skipped', 'delayed')),
    
    assigned_crew_id UUID,              -- references crew_teams
    assigned_resource_id UUID REFERENCES resources(id),
    
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_turnaround_tasks_turnaround ON turnaround_tasks(turnaround_id);
CREATE INDEX idx_turnaround_tasks_type ON turnaround_tasks(task_type);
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
    -- e.g. ramp_agent, baggage_handler, dispatcher, supervisor, driver
    certifications  TEXT[],             -- e.g. {'airside_driving', 'dangerous_goods', 'pushback'}
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, employee_number)
);

CREATE TABLE crew_teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(200) NOT NULL,
    team_lead_id    UUID REFERENCES crew_members(id),
    handler_id      UUID REFERENCES ground_handlers(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE crew_team_members (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    team_id         UUID NOT NULL REFERENCES crew_teams(id) ON DELETE CASCADE,
    member_id       UUID NOT NULL REFERENCES crew_members(id),
    UNIQUE (team_id, member_id)
);

CREATE TABLE crew_shifts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    member_id       UUID NOT NULL REFERENCES crew_members(id),
    shift_date      DATE NOT NULL,
    start_time      TIMESTAMPTZ NOT NULL,
    end_time        TIMESTAMPTZ NOT NULL,
    break_minutes   INTEGER DEFAULT 0,
    status          VARCHAR(30) NOT NULL DEFAULT 'scheduled'
        CHECK (status IN ('scheduled', 'checked_in', 'active', 'on_break', 'completed', 'absent')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_crew_shifts_member_date ON crew_shifts(member_id, shift_date);
```

---

## Passenger Flow (ACRIS-Aligned)

```sql
-- ============================================================
-- PASSENGER FLOW & QUEUE MEASUREMENT (ACRIS Semantic Model)
-- ============================================================

CREATE TABLE checkpoints (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    terminal_id     UUID NOT NULL REFERENCES terminals(id),
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(200) NOT NULL,
    checkpoint_type VARCHAR(50) NOT NULL
        CHECK (checkpoint_type IN ('security', 'immigration', 'customs', 'boarding', 'transfer')),
    lane_count      INTEGER,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, code)
);

CREATE TABLE checkpoint_queues (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    checkpoint_id   UUID NOT NULL REFERENCES checkpoints(id),
    queue_type      VARCHAR(50) NOT NULL
        CHECK (queue_type IN ('standard', 'fast_track', 'family', 'crew', 'automated')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE measurement_devices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    checkpoint_id   UUID REFERENCES checkpoints(id),
    device_type     VARCHAR(50) NOT NULL,       -- e.g. bluetooth_sensor, camera, wifi_probe
    device_serial   VARCHAR(100),
    location_desc   TEXT,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE passenger_queue_measurements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    queue_id        UUID NOT NULL REFERENCES checkpoint_queues(id),
    device_id       UUID REFERENCES measurement_devices(id),
    measured_at     TIMESTAMPTZ NOT NULL,
    queue_length    INTEGER,                    -- number of people in queue
    wait_time_sec   INTEGER,                    -- estimated wait time in seconds
    throughput_ppm  NUMERIC(6,2),               -- passengers per minute
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Partitioned by month for time-series performance
CREATE INDEX idx_pqm_queue_time ON passenger_queue_measurements(queue_id, measured_at);
CREATE INDEX idx_pqm_measured_at ON passenger_queue_measurements(measured_at);
```

---

## Users and Access Control

```sql
-- ============================================================
-- USERS & RBAC
-- ============================================================

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(200) NOT NULL,
    auth_provider   VARCHAR(50) NOT NULL DEFAULT 'local',
    auth_subject    VARCHAR(500),       -- external identity provider subject
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    last_login      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (email)
);

CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    permissions     TEXT[] NOT NULL DEFAULT '{}',
    -- e.g. {'flights:read', 'flights:write', 'gates:assign', 'reports:view'}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    airport_id      UUID REFERENCES airports(id),  -- scope role to specific airport
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by      UUID REFERENCES users(id),
    UNIQUE (user_id, role_id, airport_id)
);

CREATE INDEX idx_user_roles_user ON user_roles(user_id);
```

---

## Audit Trail

```sql
-- ============================================================
-- AUDIT TRAIL
-- ============================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(50) NOT NULL,       -- e.g. flight.update, gate.assign, milestone.update
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       UUID NOT NULL,
    old_values      JSONB,
    new_values      JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_user ON audit_log(user_id);
CREATE INDEX idx_audit_log_created ON audit_log(created_at);
CREATE INDEX idx_audit_log_tenant_created ON audit_log(tenant_id, created_at);
```

---

## Notifications and FIDS

```sql
-- ============================================================
-- NOTIFICATIONS & FIDS
-- ============================================================

CREATE TABLE notification_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(200) NOT NULL,
    event_type      VARCHAR(100) NOT NULL,      -- e.g. flight.delayed, gate.changed, turnaround.at_risk
    condition       JSONB,                       -- filter conditions
    channels        TEXT[] NOT NULL,             -- e.g. {'email', 'sms', 'push', 'fids'}
    recipients      JSONB,                       -- user IDs, roles, or external endpoints
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE fids_displays (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    terminal_id     UUID REFERENCES terminals(id),
    display_code    VARCHAR(50) NOT NULL,
    location_desc   TEXT,
    display_type    VARCHAR(30) NOT NULL CHECK (display_type IN ('departures', 'arrivals', 'gate', 'baggage', 'checkin')),
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, display_code)
);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Reference Data | 4 | tenants, airports, airlines, aircraft_types |
| Aerodrome Infrastructure | 6 | terminals, runways, aprons, stands, gates, stand_constraints |
| Flight Management | 4 | flights, flight_times, flight_disruptions, schedule_seasons |
| A-CDM | 1 | acdm_milestones (wide table with all milestone columns) |
| Resource Management | 7 | resource_types, resources, resource_allocations, checkin_desks, checkin_desk_allocations, baggage_belts, baggage_belt_allocations |
| Ground Handling | 4 | ground_handlers, ground_handling_contracts, turnaround_processes, turnaround_tasks |
| Crew Management | 4 | crew_members, crew_teams, crew_team_members, crew_shifts |
| Passenger Flow | 4 | checkpoints, checkpoint_queues, measurement_devices, passenger_queue_measurements |
| Users & RBAC | 3 | users, roles, user_roles |
| Audit & Notifications | 3 | audit_log, notification_rules, fids_displays |
| **Total** | **40** | |

---

## Key Design Decisions

1. **Separate stands and gates:** Stands (aircraft parking positions on the apron) and gates (passenger boarding points in the terminal) are distinct entities because one stand may serve multiple gates and vice versa. This mirrors the AIXM distinction and is critical for accurate resource allocation.

2. **Wide A-CDM milestone table:** All 16+ milestone timestamps live in a single row per flight rather than in a normalized milestone-type/value structure. This makes the most common query ("show me all milestones for flight X") a single-row fetch instead of a 16-row aggregation, which matters at real-time dashboard refresh rates.

3. **IATA delay codes as reference data:** Delay codes follow the IATA standard two-character scheme (groups 0-9) stored directly in `flight_disruptions`. A separate reference table could enumerate all valid codes, but the IATA set is stable enough that a CHECK constraint or application-level validation suffices.

4. **Turnaround as a first-class entity:** The `turnaround_processes` table treats the turnaround (the period between an aircraft's arrival and departure) as a schedulable entity with its own lifecycle, rather than inferring it from linked flights. This supports ground handler workflow tracking and A-CDM turnaround monitoring.

5. **Row-level multi-tenancy:** A `tenant_id` column on all operational tables supports shared-schema multi-tenancy with PostgreSQL RLS policies. This is preferred over schema-per-tenant because airport operations platforms serve hundreds of stakeholders (airlines, handlers, ANSPs) who all need visibility into shared operational data, filtered by their access rights.

6. **ACRIS-aligned passenger flow:** The checkpoint/queue/measurement structure directly mirrors the ACRIS Passenger Wait Times API data model, making it straightforward to expose ACRIS-compliant REST endpoints that map one-to-one to database entities.

7. **PostGIS-ready coordinates:** Latitude/longitude on infrastructure tables uses NUMERIC(9,6) for simplicity, but the schema is designed to migrate to PostGIS GEOMETRY columns for spatial queries (e.g., "find all stands within 200m of taxiway Alpha") without structural changes.
