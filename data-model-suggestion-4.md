# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Airport Operations Management · Created: 2026-05-22

## Philosophy

This model combines relational tables for structured operational data (flights, schedules, resources) with a property graph layer for modeling the complex, many-to-many relationships that dominate airport operations: airline-handler-airport contracts, stand adjacency constraints, codeshare networks, crew-to-task assignments, and flight connection chains. The graph layer uses PostgreSQL's native capabilities (recursive CTEs, ltree, or dedicated graph tables) rather than requiring a separate graph database, keeping the deployment stack simple.

The motivation comes from the relationship-heavy nature of airport operations. A single delayed arrival triggers a cascade: its departure stand becomes late, the outbound flight on that stand is delayed, the ground crew assigned to that turnaround must be reallocated, downstream connecting passengers miss connections, and the check-in desk allocation for the departing flight may need extending. Tracing these cascading effects is a graph traversal problem. Relational joins can express each individual hop, but multi-hop traversals (e.g., "show me all flights affected by the delay of BA123") become unwieldy. A graph layer makes these traversals natural.

The architecture is inspired by systems like Neo4j-backed logistics platforms and LinkedIn's graph-relational approach, adapted for PostgreSQL. Operational tables remain relational for transactional integrity and standards-aligned field definitions. The graph layer adds a lightweight adjacency model (`graph_edges` table) that connects any entity to any other entity with typed, weighted, temporal edges. This supports AI-driven conflict detection, impact analysis, and recommendation engines that need to traverse relationship networks.

**Best for:** Airports with complex stakeholder ecosystems, codeshare-heavy operations, cascading delay analysis, and AI-driven conflict resolution.

**Trade-offs:**
- (+) Natural representation of cascading dependencies (delays, resource conflicts)
- (+) Multi-hop relationship queries (impact analysis) are fast and expressive
- (+) Flexible: new relationship types added without schema changes
- (+) Powers AI/ML features like conflict prediction and impact scoring
- (+) Stakeholder network (airline-handler-airport contracts) is first-class
- (-) Two mental models: relational for CRUD, graph for relationships
- (-) Graph edge table grows large (hundreds of thousands of edges per day at a busy hub)
- (-) Requires graph-aware query patterns (recursive CTEs or custom traversal functions)
- (-) Edge consistency must be maintained when relational data changes
- (-) Less conventional — team must learn graph thinking

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IATA AIDX | Flight data fields map to AIDX elements in relational tables; codeshare relationships modeled as graph edges |
| IATA SSIM | Schedule data in relational tables; season-to-flight relationships tracked as graph edges |
| A-CDM / EUROCONTROL | Milestone data in relational tables; milestone dependency chains (TOBT -> TSAT -> TTOT) modeled as graph edges for causal analysis |
| ACRIS Semantic Model | The ACRIS semantic model itself is graph-structured (knowledge layer + relationships); graph edges mirror ACRIS entity relationships |
| AIXM 5.1 | Aerodrome topology (runway-taxiway-apron-stand) modeled as graph edges for taxi route calculation |
| ICAO Annex 14 | Stand adjacency constraints are graph edges with constraint metadata |
| ISO 3166 | Country codes in relational tables; jurisdiction hierarchies (country -> region -> airport) as graph paths |

---

## Graph Layer

```sql
-- ============================================================
-- GRAPH LAYER (property graph on PostgreSQL)
-- ============================================================

-- Every entity that participates in the graph is registered as a node
CREATE TABLE graph_nodes (
    node_id         UUID PRIMARY KEY,           -- same as the entity's PK in its relational table
    tenant_id       UUID NOT NULL,
    node_type       VARCHAR(50) NOT NULL,        -- Flight, Stand, Gate, Airline, Handler, CrewMember, etc.
    label           VARCHAR(300) NOT NULL,       -- human-readable label (e.g. "BA123 15-Jun")
    properties      JSONB NOT NULL DEFAULT '{}', -- denormalized key properties for graph queries
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_graph_nodes_type ON graph_nodes(node_type);
CREATE INDEX idx_graph_nodes_tenant ON graph_nodes(tenant_id);
CREATE INDEX idx_graph_nodes_properties ON graph_nodes USING gin(properties);

-- Directed edges between nodes, with type, weight, and temporal validity
CREATE TABLE graph_edges (
    edge_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    source_id       UUID NOT NULL REFERENCES graph_nodes(node_id),
    target_id       UUID NOT NULL REFERENCES graph_nodes(node_id),
    edge_type       VARCHAR(100) NOT NULL,
    
    -- Temporal validity (many airport relationships are time-bounded)
    valid_from      TIMESTAMPTZ,
    valid_to        TIMESTAMPTZ,
    
    -- Weight/score for prioritization and AI scoring
    weight          NUMERIC(8,4) DEFAULT 1.0,
    
    -- Edge properties
    properties      JSONB NOT NULL DEFAULT '{}',
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_graph_edges_source ON graph_edges(source_id, edge_type);
CREATE INDEX idx_graph_edges_target ON graph_edges(target_id, edge_type);
CREATE INDEX idx_graph_edges_type ON graph_edges(edge_type);
CREATE INDEX idx_graph_edges_temporal ON graph_edges(valid_from, valid_to);
CREATE INDEX idx_graph_edges_properties ON graph_edges USING gin(properties);

-- ============================================================
-- EDGE TYPE TAXONOMY
-- ============================================================

-- Infrastructure relationships:
--   TERMINAL_HAS_GATE       — Terminal -> Gate
--   STAND_SERVES_GATE       — Stand -> Gate
--   STAND_ADJACENT_TO       — Stand <-> Stand (with constraint properties)
--   APRON_CONTAINS_STAND    — Apron -> Stand
--   RUNWAY_FEEDS_TAXIWAY    — Runway -> Taxiway (for taxi route graph)
--   TAXIWAY_REACHES_APRON   — Taxiway -> Apron

-- Flight relationships:
--   FLIGHT_ASSIGNED_STAND   — Flight -> Stand (temporal: valid_from/to = block time window)
--   FLIGHT_ASSIGNED_GATE    — Flight -> Gate
--   FLIGHT_OPERATED_BY      — Flight -> Airline
--   FLIGHT_CODESHARE_OF     — Flight -> Flight (codeshare relationship)
--   FLIGHT_CONNECTS_TO      — Flight -> Flight (passenger connection, with MCT weight)
--   FLIGHT_TURNAROUND_OF    — Departure Flight -> Arrival Flight (same aircraft)
--   FLIGHT_USES_AIRCRAFT    — Flight -> Aircraft (tail number node)

-- Stakeholder relationships:
--   AIRLINE_CONTRACTED_HANDLER  — Airline -> Handler (with service type properties)
--   HANDLER_OPERATES_AT         — Handler -> Airport
--   AIRLINE_HOME_TERMINAL       — Airline -> Terminal (preferred terminal)
--   AIRLINE_PREFERS_STAND       — Airline -> Stand (with priority weight)

-- Operational relationships:
--   TURNAROUND_FOR_FLIGHT      — Turnaround -> Flight
--   TASK_PART_OF_TURNAROUND    — Task -> Turnaround
--   CREW_ASSIGNED_TO_TASK      — CrewMember -> Task
--   RESOURCE_ALLOCATED_TO      — Resource -> Flight/Stand
--   DELAY_CAUSED_BY            — Flight delay -> root cause (Flight, Resource, Weather)
--   DELAY_IMPACTS              — Flight -> downstream Flight (cascading delay)

-- A-CDM relationships:
--   MILESTONE_DEPENDS_ON       — Milestone -> Milestone (TSAT depends on TOBT)
--   MILESTONE_ISSUED_BY        — Milestone -> Stakeholder (who declared/issued)

-- Example edge: stand adjacency constraint
-- {
--   edge_type: "STAND_ADJACENT_TO",
--   source_id: <stand_501_uuid>,
--   target_id: <stand_502_uuid>,
--   properties: {
--     "constraint_type": "full_block",
--     "when_icao_cat_gte": "E",
--     "when_wingspan_gt_m": 52.0,
--     "direction": "bidirectional"
--   }
-- }

-- Example edge: codeshare
-- {
--   edge_type: "FLIGHT_CODESHARE_OF",
--   source_id: <aa6100_flight_uuid>,
--   target_id: <ba123_flight_uuid>,
--   properties: {
--     "marketing_airline": "AA",
--     "marketing_flight": "6100",
--     "operating_airline": "BA",
--     "operating_flight": "123"
--   }
-- }

-- Example edge: cascading delay
-- {
--   edge_type: "DELAY_IMPACTS",
--   source_id: <delayed_arrival_uuid>,
--   target_id: <affected_departure_uuid>,
--   weight: 0.85,  -- confidence score from AI prediction
--   properties: {
--     "impact_type": "turnaround_compression",
--     "estimated_delay_minutes": 20,
--     "affected_pax_connections": 47
--   }
-- }
```

---

## Relational Core: Flight Operations

```sql
-- ============================================================
-- REFERENCE DATA
-- ============================================================

CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(200) NOT NULL,
    tenant_type     VARCHAR(50) NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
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
    latitude        NUMERIC(9,6),
    longitude       NUMERIC(9,6),
    elevation_ft    INTEGER,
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

CREATE TABLE stands (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    terminal_id     UUID REFERENCES terminals(id),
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

CREATE TABLE gates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    terminal_id     UUID NOT NULL REFERENCES terminals(id),
    stand_id        UUID REFERENCES stands(id),
    code            VARCHAR(20) NOT NULL,
    gate_type       VARCHAR(30) NOT NULL,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, code)
);

CREATE TABLE airlines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    iata_code       CHAR(2) NOT NULL UNIQUE,
    icao_code       CHAR(3),
    name            VARCHAR(300) NOT NULL,
    country_code    CHAR(2),
    alliance        VARCHAR(50),
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE aircraft_types (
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

-- ============================================================
-- FLIGHTS
-- ============================================================

CREATE TABLE flights (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL REFERENCES tenants(id),
    airport_id          UUID NOT NULL REFERENCES airports(id),
    airline_id          UUID NOT NULL REFERENCES airlines(id),
    flight_number       VARCHAR(10) NOT NULL,
    direction           CHAR(1) NOT NULL CHECK (direction IN ('A', 'D')),
    origin_iata         CHAR(3),
    destination_iata    CHAR(3),
    aircraft_type_id    UUID REFERENCES aircraft_types(id),
    aircraft_registration VARCHAR(20),
    
    scheduled_date      DATE NOT NULL,
    scheduled_time      TIMESTAMPTZ NOT NULL,
    estimated_time      TIMESTAMPTZ,
    actual_time         TIMESTAMPTZ,
    
    terminal_id         UUID REFERENCES terminals(id),
    stand_id            UUID REFERENCES stands(id),
    gate_id             UUID REFERENCES gates(id),
    
    flight_status       VARCHAR(30) NOT NULL DEFAULT 'scheduled',
    
    pax_booked          INTEGER,
    pax_checked_in      INTEGER,
    pax_boarded         INTEGER,
    
    linked_flight_id    UUID REFERENCES flights(id),
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_flights_airport_date ON flights(airport_id, scheduled_date);
CREATE INDEX idx_flights_airline ON flights(airline_id);
CREATE INDEX idx_flights_status ON flights(flight_status);
CREATE INDEX idx_flights_stand ON flights(stand_id);
CREATE INDEX idx_flights_tenant_date ON flights(tenant_id, scheduled_date);

-- ============================================================
-- A-CDM MILESTONES
-- ============================================================

CREATE TABLE acdm_milestones (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    flight_id       UUID NOT NULL REFERENCES flights(id) ON DELETE CASCADE,
    
    tobt            TIMESTAMPTZ,
    tsat            TIMESTAMPTZ,
    ttot            TIMESTAMPTZ,
    tldt            TIMESTAMPTZ,
    tibt            TIMESTAMPTZ,
    aobt            TIMESTAMPTZ,
    asat            TIMESTAMPTZ,
    atot            TIMESTAMPTZ,
    aldt            TIMESTAMPTZ,
    aibt            TIMESTAMPTZ,
    eobt            TIMESTAMPTZ,
    eldt            TIMESTAMPTZ,
    eibt            TIMESTAMPTZ,
    ctot            TIMESTAMPTZ,
    ctot_source     VARCHAR(50),
    
    boarding_start  TIMESTAMPTZ,
    boarding_end    TIMESTAMPTZ,
    doors_closed    TIMESTAMPTZ,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (flight_id)
);

CREATE INDEX idx_acdm_milestones_flight ON acdm_milestones(flight_id);

-- ============================================================
-- FLIGHT DISRUPTIONS
-- ============================================================

CREATE TABLE flight_disruptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    flight_id       UUID NOT NULL REFERENCES flights(id) ON DELETE CASCADE,
    disruption_type VARCHAR(50) NOT NULL,
    delay_code      CHAR(2),
    delay_minutes   INTEGER,
    reason          TEXT,
    reported_by     VARCHAR(100),
    reported_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_disruptions_flight ON flight_disruptions(flight_id);
```

---

## Ground Handling and Resources

```sql
-- ============================================================
-- GROUND HANDLING
-- ============================================================

CREATE TABLE ground_handlers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(300) NOT NULL,
    iata_code       VARCHAR(10),
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE turnaround_processes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    flight_id       UUID NOT NULL REFERENCES flights(id),
    handler_id      UUID REFERENCES ground_handlers(id),
    
    planned_start   TIMESTAMPTZ NOT NULL,
    planned_end     TIMESTAMPTZ NOT NULL,
    actual_start    TIMESTAMPTZ,
    actual_end      TIMESTAMPTZ,
    
    status          VARCHAR(30) NOT NULL DEFAULT 'planned',
    at_risk         BOOLEAN NOT NULL DEFAULT FALSE,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_turnaround_flight ON turnaround_processes(flight_id);

CREATE TABLE turnaround_tasks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    turnaround_id   UUID NOT NULL REFERENCES turnaround_processes(id) ON DELETE CASCADE,
    task_type       VARCHAR(50) NOT NULL,
    sequence_order  INTEGER NOT NULL,
    planned_start   TIMESTAMPTZ,
    planned_end     TIMESTAMPTZ,
    actual_start    TIMESTAMPTZ,
    actual_end      TIMESTAMPTZ,
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tasks_turnaround ON turnaround_tasks(turnaround_id);

-- ============================================================
-- RESOURCES
-- ============================================================

CREATE TABLE resources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    resource_category VARCHAR(50) NOT NULL,
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(200),
    status          VARCHAR(30) NOT NULL DEFAULT 'available',
    attributes      JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);

CREATE TABLE resource_allocations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    resource_id     UUID NOT NULL REFERENCES resources(id),
    flight_id       UUID REFERENCES flights(id),
    allocated_from  TIMESTAMPTZ NOT NULL,
    allocated_to    TIMESTAMPTZ NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'planned',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_res_alloc_resource ON resource_allocations(resource_id, allocated_from, allocated_to);

-- ============================================================
-- CREW
-- ============================================================

CREATE TABLE crew_members (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    handler_id      UUID REFERENCES ground_handlers(id),
    employee_number VARCHAR(50) NOT NULL,
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    role            VARCHAR(50) NOT NULL,
    certifications  TEXT[],
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, employee_number)
);

CREATE TABLE crew_shifts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    member_id       UUID NOT NULL REFERENCES crew_members(id),
    shift_date      DATE NOT NULL,
    start_time      TIMESTAMPTZ NOT NULL,
    end_time        TIMESTAMPTZ NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'scheduled',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_crew_shifts_member ON crew_shifts(member_id, shift_date);
```

---

## Passenger Flow and Users

```sql
-- ============================================================
-- PASSENGER FLOW
-- ============================================================

CREATE TABLE checkpoints (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    airport_id      UUID NOT NULL REFERENCES airports(id),
    terminal_id     UUID NOT NULL REFERENCES terminals(id),
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(200) NOT NULL,
    checkpoint_type VARCHAR(50) NOT NULL,
    lane_count      INTEGER,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (airport_id, code)
);

CREATE TABLE queue_measurements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    checkpoint_id   UUID NOT NULL REFERENCES checkpoints(id),
    queue_type      VARCHAR(50) NOT NULL,
    measured_at     TIMESTAMPTZ NOT NULL,
    queue_length    INTEGER,
    wait_time_sec   INTEGER,
    throughput_ppm  NUMERIC(6,2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_queue_meas_checkpoint ON queue_measurements(checkpoint_id, measured_at);

-- ============================================================
-- USERS & RBAC
-- ============================================================

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           VARCHAR(320) NOT NULL UNIQUE,
    display_name    VARCHAR(200) NOT NULL,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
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
    old_values      JSONB,
    new_values      JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_time ON audit_log(created_at);
```

---

## Graph Traversal Functions and Queries

```sql
-- ============================================================
-- GRAPH TRAVERSAL UTILITIES
-- ============================================================

-- Function: Find all entities reachable from a source within N hops
-- Use case: "What is the blast radius of BA123's delay?"
CREATE OR REPLACE FUNCTION graph_traverse(
    p_source_id UUID,
    p_edge_types TEXT[],
    p_max_depth INTEGER DEFAULT 3,
    p_valid_at TIMESTAMPTZ DEFAULT now()
)
RETURNS TABLE (
    node_id UUID,
    node_type VARCHAR(50),
    label VARCHAR(300),
    depth INTEGER,
    path UUID[],
    edge_types_used TEXT[]
) AS $$
WITH RECURSIVE traversal AS (
    -- Base case: the starting node
    SELECT
        gn.node_id,
        gn.node_type,
        gn.label,
        0 AS depth,
        ARRAY[gn.node_id] AS path,
        ARRAY[]::TEXT[] AS edge_types_used
    FROM graph_nodes gn
    WHERE gn.node_id = p_source_id
    
    UNION ALL
    
    -- Recursive case: follow edges
    SELECT
        gn.node_id,
        gn.node_type,
        gn.label,
        t.depth + 1,
        t.path || gn.node_id,
        t.edge_types_used || ge.edge_type
    FROM traversal t
    JOIN graph_edges ge ON ge.source_id = t.node_id
    JOIN graph_nodes gn ON gn.node_id = ge.target_id
    WHERE t.depth < p_max_depth
      AND ge.edge_type = ANY(p_edge_types)
      AND NOT gn.node_id = ANY(t.path)  -- prevent cycles
      AND (ge.valid_from IS NULL OR ge.valid_from <= p_valid_at)
      AND (ge.valid_to IS NULL OR ge.valid_to >= p_valid_at)
)
SELECT * FROM traversal WHERE depth > 0
ORDER BY depth, node_type, label;
$$ LANGUAGE SQL STABLE;

-- ============================================================
-- EXAMPLE: Delay impact analysis
-- "Show all flights impacted by the delay of flight X"
-- ============================================================

-- Step 1: Create delay impact edges when a delay is detected
-- (done by application code or trigger)
--
-- INSERT INTO graph_edges (tenant_id, source_id, target_id, edge_type, weight, properties)
-- VALUES ($tenant, $delayed_flight, $impacted_flight, 'DELAY_IMPACTS', 0.85,
--   '{"impact_type": "turnaround_compression", "estimated_delay_minutes": 20}');

-- Step 2: Traverse the impact graph
SELECT
    t.node_id AS impacted_flight_id,
    t.label AS flight_label,
    t.depth AS impact_depth,
    f.scheduled_time,
    f.flight_status,
    f.stand_id
FROM graph_traverse(
    $delayed_flight_id,
    ARRAY['DELAY_IMPACTS', 'FLIGHT_CONNECTS_TO', 'FLIGHT_TURNAROUND_OF'],
    5  -- up to 5 hops of cascading impact
) t
JOIN flights f ON f.id = t.node_id
ORDER BY t.depth, f.scheduled_time;

-- ============================================================
-- EXAMPLE: Stand conflict detection
-- "Which stands conflict with stand 501 for an ICAO cat E aircraft?"
-- ============================================================

SELECT
    gn.node_id AS conflicting_stand_id,
    gn.label AS stand_label,
    ge.properties->>'constraint_type' AS constraint_type,
    ge.properties->>'when_icao_cat_gte' AS min_icao_cat
FROM graph_edges ge
JOIN graph_nodes gn ON gn.node_id = ge.target_id
WHERE ge.source_id = $stand_501_id
  AND ge.edge_type = 'STAND_ADJACENT_TO'
  AND (ge.properties->>'when_icao_cat_gte') <= 'E';

-- ============================================================
-- EXAMPLE: Airline-handler network
-- "Which handlers serve BA at LHR, and what other airlines do they serve?"
-- ============================================================

WITH ba_handlers AS (
    SELECT ge.target_id AS handler_id, gn.label AS handler_name
    FROM graph_edges ge
    JOIN graph_nodes gn ON gn.node_id = ge.target_id
    WHERE ge.source_id = $ba_airline_id
      AND ge.edge_type = 'AIRLINE_CONTRACTED_HANDLER'
      AND ge.valid_from <= now() AND (ge.valid_to IS NULL OR ge.valid_to >= now())
      AND ge.properties->>'airport_iata' = 'LHR'
)
SELECT
    bh.handler_name,
    gn_airline.label AS other_airline,
    ge2.properties->>'service_types' AS services
FROM ba_handlers bh
JOIN graph_edges ge2 ON ge2.target_id = bh.handler_id
    AND ge2.edge_type = 'AIRLINE_CONTRACTED_HANDLER'
    AND ge2.source_id != $ba_airline_id
    AND ge2.valid_from <= now() AND (ge2.valid_to IS NULL OR ge2.valid_to >= now())
JOIN graph_nodes gn_airline ON gn_airline.node_id = ge2.source_id;

-- ============================================================
-- EXAMPLE: Passenger connection analysis
-- "Which connecting passengers are at risk from BA123's delay?"
-- ============================================================

SELECT
    ge.properties->>'pax_count' AS connecting_pax,
    ge.properties->>'mct_minutes' AS minimum_connect_time,
    f_onward.flight_number AS onward_flight,
    f_onward.scheduled_time AS onward_departure,
    ge.weight AS connection_risk_score
FROM graph_edges ge
JOIN flights f_onward ON f_onward.id = ge.target_id
WHERE ge.source_id = $ba123_flight_id
  AND ge.edge_type = 'FLIGHT_CONNECTS_TO'
  AND ge.weight > 0.5  -- AI-scored risk above 50%
ORDER BY ge.weight DESC;
```

---

## Graph Maintenance Triggers

```sql
-- ============================================================
-- AUTOMATIC GRAPH NODE REGISTRATION
-- When a flight is created, register it as a graph node
-- ============================================================

CREATE OR REPLACE FUNCTION register_flight_graph_node()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO graph_nodes (node_id, tenant_id, node_type, label, properties)
    VALUES (
        NEW.id,
        NEW.tenant_id,
        'Flight',
        NEW.flight_number || ' ' || NEW.scheduled_date::TEXT,
        jsonb_build_object(
            'airline_id', NEW.airline_id,
            'direction', NEW.direction,
            'scheduled_time', NEW.scheduled_time,
            'origin', NEW.origin_iata,
            'destination', NEW.destination_iata
        )
    )
    ON CONFLICT (node_id) DO UPDATE SET
        label = EXCLUDED.label,
        properties = EXCLUDED.properties,
        updated_at = now();
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_flight_graph_node
    AFTER INSERT OR UPDATE ON flights
    FOR EACH ROW
    EXECUTE FUNCTION register_flight_graph_node();

-- When a stand assignment changes, update graph edges
CREATE OR REPLACE FUNCTION update_stand_assignment_edge()
RETURNS TRIGGER AS $$
BEGIN
    -- Remove old stand edge if exists
    IF OLD.stand_id IS NOT NULL THEN
        UPDATE graph_edges
        SET valid_to = now()
        WHERE source_id = NEW.id
          AND edge_type = 'FLIGHT_ASSIGNED_STAND'
          AND valid_to IS NULL;
    END IF;
    
    -- Create new stand edge
    IF NEW.stand_id IS NOT NULL THEN
        INSERT INTO graph_edges (tenant_id, source_id, target_id, edge_type, valid_from, properties)
        VALUES (
            NEW.tenant_id,
            NEW.id,
            NEW.stand_id,
            'FLIGHT_ASSIGNED_STAND',
            now(),
            jsonb_build_object('flight_number', NEW.flight_number)
        );
    END IF;
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_stand_assignment_edge
    AFTER UPDATE OF stand_id ON flights
    FOR EACH ROW
    WHEN (OLD.stand_id IS DISTINCT FROM NEW.stand_id)
    EXECUTE FUNCTION update_stand_assignment_edge();
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Graph Layer | 2 | graph_nodes, graph_edges (core of the architecture) |
| Reference Data | 4 | tenants, airports, airlines, aircraft_types |
| Infrastructure | 3 | terminals, stands, gates |
| Flight Management | 3 | flights, acdm_milestones, flight_disruptions |
| Ground Handling | 4 | ground_handlers, turnaround_processes, turnaround_tasks |
| Resources | 2 | resources, resource_allocations |
| Crew | 2 | crew_members, crew_shifts |
| Passenger Flow | 2 | checkpoints, queue_measurements |
| Users & RBAC | 3 | users, roles, user_roles |
| Audit | 1 | audit_log |
| **Total** | **26** | Plus triggers and functions for graph maintenance |

---

## Key Design Decisions

1. **Graph on PostgreSQL, not a separate graph database:** Using a `graph_nodes`/`graph_edges` adjacency model in PostgreSQL keeps the deployment stack to a single database. For airports handling up to ~500 flights/day, PostgreSQL recursive CTEs and indexed edge lookups are performant enough. If an airport exceeds ~2,000 flights/day with dense codeshare networks, a dedicated graph database (Neo4j, Amazon Neptune) could be introduced as a secondary read model synced from the PostgreSQL source.

2. **Temporal edges:** Most airport relationships are time-bounded (a stand assignment lasts 2 hours, a handler contract lasts a year, a codeshare is seasonal). The `valid_from`/`valid_to` columns on edges support temporal queries natively, so historical graph traversals ("who handled BA flights at LHR in summer 2025?") work without replaying events.

3. **Weighted edges for AI scoring:** The `weight` column on edges serves double duty: for static relationships it represents priority (airline stand preferences), and for AI-generated relationships (delay impact predictions) it represents confidence scores. This allows the graph to carry probabilistic data alongside deterministic operational data.

4. **Relational tables for CRUD, graph for analysis:** Day-to-day operational CRUD (update flight status, record milestone, assign gate) uses the relational tables directly. The graph layer is populated by triggers and application-level event handlers, and consumed primarily by analytical queries, AI models, and decision-support tools. This separation means the graph layer can be rebuilt from relational data if needed.

5. **Triggers for graph consistency:** PostgreSQL triggers automatically register graph nodes when entities are created and update graph edges when assignments change. This ensures the graph stays consistent with relational data without requiring application-level dual-write logic. The trade-off is slight write overhead and tighter coupling to the database.

6. **Edge types are strings, not a foreign key:** Edge types are free-form strings rather than references to an enumeration table. This allows rapid introduction of new relationship types (e.g., when adding sustainability analysis, create `FLIGHT_CARBON_CONTRIBUTES_TO` edges) without schema changes. Application code validates edge types.

7. **Stand adjacency as graph edges:** Stand adjacency constraints (ICAO Annex 14 clearance rules) are modeled as graph edges rather than a separate constraint table. This allows the constraint checker to use the same graph traversal functions as impact analysis, and it naturally handles multi-hop constraints (stand A blocks stand B, which when blocked prevents use of stand C's jetbridge).
