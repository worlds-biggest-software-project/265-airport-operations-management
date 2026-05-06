# Standards & API Reference

> Project: Airport Operations Management · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

**ISO 9001 — Quality Management Systems**
- URL: https://www.iso.org/iso-9001-quality-management.html
- Directly applicable to airport operations platforms. Many airports and ground handlers are ISO 9001 certified; software serving them must align with process audit trails, non-conformance tracking, and document control requirements.

**ISO 14001 — Environmental Management Systems**
- URL: https://www.iso.org/iso-14001-environmental-management.html
- Relevant to sustainability modules within airport operations software. Airports use ISO 14001 to manage carbon footprint, noise, and waste; operational platforms are increasingly expected to surface energy and APU-usage metrics aligned with this standard.

**ISO 45001 — Occupational Health & Safety Management**
- URL: https://www.iso.org/iso-45001-occupational-health-and-safety.html
- Governs health and safety risk management. Ground handling crew scheduling and airside access control modules in airport operations software must account for mandatory rest periods, PPE compliance, and incident reporting in line with ISO 45001.

**ISO 19157 — Geographic Information Data Quality (successor to ISO 19114)**
- URL: https://www.iso.org/standard/60093.html
- Provides quality evaluation procedures for geographic datasets. Applicable to aerodrome mapping data, stand layouts, and spatial data within gate assignment and resource management modules.

### W3C & IETF Standards

**RFC 7231 — HTTP/1.1 Semantics and Content**
- URL: https://datatracker.ietf.org/doc/html/rfc7231
- Baseline for all REST APIs in airport operations platforms. All vendor APIs (SITA, OAG, FlightAware AeroAPI, Amadeus) are HTTP-based and governed by this specification.

**RFC 8288 — Web Linking (HATEOAS)**
- URL: https://datatracker.ietf.org/doc/html/rfc8288
- Used by ACRIS-compliant REST APIs to express resource relationships in hypermedia-driven airport data services.

**RFC 7519 — JSON Web Token (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- JWT is the primary token format for securing modern airport operations APIs, including ACRIS and AeroAPI. RFC 9068 (JWT Profile for OAuth 2.0 Access Tokens) is the more recent companion specification.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- De facto authentication mechanism for aviation APIs. SITA, Amadeus, and OAG all require OAuth 2.0 client credential flows for system-to-system integration. Asymmetric token signing (RS256/ES256) is recommended per NIST guidance.

**OpenAPI Specification 3.x**
- URL: https://spec.openapis.org/oas/latest.html
- The ACRIS Passenger Wait Times and Seamless Travel APIs are defined using OpenAPI 3.0.1. OpenAPI is the de facto standard for describing REST APIs across all major aviation data providers.

### Aviation-Specific Data Exchange Standards

**IATA SSIM — Standard Schedules Information Manual (36th Edition, 2026)**
- URL: https://www.iata.org/en/publications/manuals/standard-schedules-information/
- The foundational standard for airline schedule data exchange. Defines message formats including SCR (Schedule Change Request), SHL (Schedule History), MVT (Movement), and SSM (Standard Schedule Message). Uses a fixed-width 200-byte flat file format with five record types. Required for AODB integration; 36th edition (2026) adds new aircraft type codes, clarifies General Information data elements, and introduces new Assignment Principle Codes.

**IATA AIDX — Aviation Information Data Exchange**
- URL: https://www.iata.org/en/publications/info-data-exchange/
- Implementation Guide: https://www.iata.org/contentassets/cfe998bcf9214859afda9c8bf4ff75c3/aidx-xml-imp-guide-v22.1.pdf
- Global XML messaging standard for operational flight data exchange between airlines, airports, and third parties. Endorsed by IATA and ACI. Contains 180 data elements covering flight identification, operational times, disruption details, resource requirements, passenger/baggage/cargo statistics, and aircraft details. The current standard for A-CDM information exchange and supported by ICAO as the recommended A-CDM data exchange format.

**FIXM — Flight Information Exchange Model**
- URL: https://www.fixm.aero/
- EUROCONTROL/FAA: https://www.eurocontrol.int/model/flight-information-exchange-model
- Internationally harmonised data standard for flight and flow information, traceable to ICAO requirements. Implemented in UML and XML; supports the FF-ICE (Flight and Flow Information for a Collaborative Environment) concept. Uses a Core-and-Extensions architecture. API calls are defined using OpenAPI 3.0.1. Co-governed by EUROCONTROL, FAA, and the FIXM Change Control Board under ICAO ATMRPP supervision.

**AIXM — Aeronautical Information Exchange Model**
- URL: https://aixm.aero/
- EUROCONTROL: https://www.eurocontrol.int/model/aeronautical-information-exchange-model
- Global standard for encoding and distributing digital aeronautical information. Developed by EUROCONTROL, FAA, and NGA. Based on GML (Geography Markup Language) v3.2.1 for positional and shape data. Covers airport area data, airspace structures, procedures, routes, and NOTAMs. Current version is AIXM 5.1. Relevant to gate geometry, stand definitions, and aerodrome mapping layers within operations platforms.

**ARINC 424 — Navigation System Database Standard**
- URL: https://www.airlines.org/dataset/arinc-standards/
- Text-based navigation data format representing airports, runways, routes, waypoints, navigation aids, and procedures. Used in FMS integration and airside planning modules that require precise geographic and procedural references.

### Collaborative Decision-Making Standards

**EUROCONTROL A-CDM Specification**
- URL: https://www.eurocontrol.int/publication/eurocontrol-specification-airport-collaborative-decision-making-cdm
- PDF: https://www.eurocontrol.int/sites/default/files/2025-01/eurocontrol-specification-for-acdm.pdf
- Defines the requirements for Airport Collaborative Decision Making implementation across ECAC airports. Describes the milestones approach, Target Off-Block Time (TOBT) management, and information sharing between airport operators, airlines, ground handlers, and ATC. Fully implemented at 34 European airports. AIDX is the recommended data exchange format for A-CDM milestones.

**SWIM — System Wide Information Management**
- FAA: https://www.faa.gov/air_traffic/technology/swim
- EUROCONTROL: https://www.eurocontrol.int/concept/system-wide-information-management
- Global ATM initiative to harmonise the exchange of aeronautical, weather, and flight information across all airspace users. Provides a Service-Oriented Architecture (SOA) enterprise infrastructure based on open standards and web technologies. Defined in ICAO's Global Air Navigation Plan (GANP) under Aviation System Block Upgrades B1-SWIM and B2-SWIM. Represents the next-generation backbone for AODB connectivity and real-time operational data feeds.

### Aerodrome Design & Operations

**ICAO Annex 14 — Aerodromes (Amendment 18)**
- URL: https://store.icao.int/en/annex-14-aerodromes
- ACI Training: https://aci.aero/programs-and-services/global-training/airport-safety-training/aci-icao-implementing-annex-14-advanced-aerodrome-design-and-operations/
- International standards for aerodrome design and operations. Amendment 18 introduces provisions effective 26 October 2026 (ground handling visual aids) and 21 October 2030 (obstacle surfaces). Directly influences gate assignment constraint logic, stand clearance rules, and lighting system integration in operations management platforms.

### Security & Compliance Standards

**NIST SP 800-53 Rev. 5 — Security and Privacy Controls**
- URL: https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
- Comprehensive security and privacy controls framework applicable to airport IT systems. Covers access control, audit logging, incident response, and data integrity — all relevant to multi-stakeholder airport operations platforms with sensitive operational data.

**OWASP API Security Top 10**
- URL: https://owasp.org/API-Security/editions/2023/en/0x00-header/
- Industry reference for API security risks. Applicable to all public-facing or partner-facing APIs in airport operations platforms, covering broken object-level authorisation, excessive data exposure, and rate limiting.

**GDPR — General Data Protection Regulation (EU 2016/679)**
- URL: https://gdpr-info.eu/
- Applies to any airport operations platform processing personal data of EU residents, including passenger flow data, biometric processing, PNR data sharing with ground handlers and border control authorities. Penalties up to €20 million or 4% of global turnover. IATA is advocating for ICAO to convene a multi-disciplinary group to address fragmentation of national data protection laws across aviation.

---

## Similar Products — Developer Documentation & APIs

### SITA AirConnect / developer.aero

- **Description:** SITA is the world's largest aviation IT provider, operating at 1,000+ airports globally. Its developer portal (developer.aero) provides open APIs for flight information, schedules, status, and airport operations data.
- **API Documentation:** https://www.developer.aero/api-catalog
- **Key APIs:**
  - Flight Schedule API — global departure/arrival schedules by airport or flight number; returns airline, terminal, gate, aircraft type, tail number
  - Flight Status API — real-time flight status supporting ACRIS Seamless Travel specification
  - Historical Flight Status API — REST service for past flight data
  - Flight Information Display API — real-time FIDS data over multiple specifications
  - AIDX API — IATA AIDX XML messages via SITA's platform
  - ACRIS Passenger Wait Times API — OpenAPI 3.0.1-compliant, returns checkpoint and queue data
- **SDKs/Libraries:** REST/JSON; API key authentication; no publicly listed SDKs
- **Standards:** ACRIS Seamless Travel, AIDX XML, OpenAPI 3.0.1, REST
- **Authentication:** API key (register at developer.aero)

### FlightAware AeroAPI

- **Description:** FlightAware's commercial RESTful API for live and historical flight data. Used by INFORM GroundStar as an integrated data partner for real-time flight intelligence.
- **API Documentation:** https://www.flightaware.com/aeroapi/portal/documentation
- **SDKs/Libraries:** Python (github.com/fredpalmer/flightaware), Ruby (github.com/flightaware/flightxml-client-ruby)
- **Developer Guide:** https://www.flightaware.com/commercial/aeroapi/
- **Standards:** REST/JSON, OpenAPI-documented endpoints
- **Authentication:** API key
- **Pricing:** Usage-based (per query)
- **Notes:** FlightXML2 (SOAP/legacy) reached end-of-life October 2023; AeroAPI v4 is the current version. Provides flight positions, historical tracks, airport activity, and predictive ETAs via FlightAware Foresight.

### OAG Flight Info API

- **Description:** OAG provides one of the world's largest databases of airline schedules, flight status, and historical data — averaging 200,000+ schedule changes per day and 40 status updates per second. Used as a reference data source by airport operations platforms.
- **API Documentation:** https://developers.oag.com/
- **Knowledge Base:** https://knowledge.oag.com/docs/flight-info-api-getting-started
- **SDKs/Libraries:** REST/JSON; no publicly listed SDKs; interactive documentation on developer portal
- **Standards:** REST, JSON, OpenAPI
- **Authentication:** API key (subscription via developer portal)
- **Key APIs:**
  - Schedules API — flight schedules with seat capacity
  - Status API — live flight status
  - Connections API — connecting flight routing
  - Master Data API suite (2026 launch) — Locations, Carriers, and Equipment reference data

### Amadeus for Developers (Self-Service APIs)

- **Description:** Amadeus provides self-service travel APIs covering flights, destinations, and airport reference data. The enterprise AODB product is separate and not available via self-service. Public APIs are relevant for schedule feeds and airport/city lookup.
- **API Documentation:** https://developers.amadeus.com/
- **SDKs/Libraries:**
  - Python: https://github.com/amadeus4dev/amadeus-python
  - Node.js: https://github.com/amadeus4dev/amadeus-node
- **Developer Guide:** https://developers.amadeus.com/self-service/apis-docs/guides/developer-guides/quick-start/
- **Key APIs:**
  - Airport & City Search — autocomplete and airport database lookup
  - Airport Nearest Relevant — commercial airports within 500km radius
  - Airport Routes API — destinations served by a given airport
- **Standards:** REST/JSON, OpenAPI
- **Authentication:** OAuth 2.0 (client credentials)
- **Notes:** Enterprise AODB (covering 95% of world airline schedules) is available only via enterprise contract; not through the self-service portal.

### ACI ACRIS APIs (ACIWorld GitHub)

- **Description:** ACI's open standard APIs for airport community data exchange. The ACRIS Seamless Travel API is a REST-based webservice for airport, airline, flight, and service information; the Passenger Wait Times API publishes queue and checkpoint data.
- **API Documentation:** https://api.acris.aero/
- **GitHub:** https://github.com/ACIWorld/ACRIS_Seamless_Travel and https://github.com/ACIWorld/ACRIS
- **SDKs/Libraries:** OpenAPI 3.0.1 spec published; community implementations
- **Standards:** OpenAPI 3.0.1, ACRIS Semantic Model, REST/JSON
- **Authentication:** Varies by implementing airport; spec does not mandate a single auth method
- **Key Capabilities:**
  - Passenger queue and checkpoint wait times (GET by airport, checkpoint UUID, or queue UUID)
  - Flight information in ACRIS Seamless Travel format
  - A-CDM milestone data via AIDX-compatible feeds

### OpenSky Network API (Open Source / Research)

- **Description:** Non-profit, open-access ADS-B flight tracking network covering ~2,000 receivers globally (concentrated in Europe and the US). Provides real-time and historical state vectors (position, velocity, identity) for research and non-commercial uses.
- **API Documentation:** https://openskynetwork.github.io/opensky-api/
- **REST Docs:** https://openskynetwork.github.io/opensky-api/rest.html
- **SDKs/Libraries:**
  - Python: https://openskynetwork.github.io/opensky-api/python.html
  - Java binding available
- **Standards:** REST, JSON
- **Authentication:** Anonymous (limited rate) or registered user (higher rate limits)
- **Licensing:** Free for academic/governmental research; commercial licences available
- **Notes:** Useful for prototyping real-time aircraft tracking overlays and turnaround monitoring features without commercial data feed costs.

### EUROCONTROL Network Manager / B2B Services

- **Description:** EUROCONTROL provides machine-to-machine (B2B) web services for ATFM data, flight plan information, and A-CDM milestone sharing across the European Network Manager. Used by Tier-1 airports for pre-departure sequencing integration.
- **API Documentation:** https://www.eurocontrol.int/service/network-manager-b2b-web-services
- **Standards:** SOAP/XML (legacy) and evolving REST/SWIM interfaces; AIDX for A-CDM
- **Authentication:** PKI certificates (mTLS) for B2B clients
- **Notes:** Access restricted to approved stakeholders (airports, ANSPs, airlines). Not a public API; requires formal registration with EUROCONTROL Network Manager.

---

## Notes

- **AIDX vs SSIM:** SSIM governs schedule data (planning horizon, up to 365 days advance); AIDX governs operational flight data (the live operational window). Both are required in a complete airport operations platform.
- **SWIM maturity gap:** SWIM is mandated as the future data backbone by ICAO GANP, but many regional airports still rely on point-to-point SSIM and AIDX feeds. An AI-native platform should support both legacy and SWIM-native connectivity.
- **ACRIS adoption:** ACRIS APIs are open standard but adoption is uneven — larger airports publish wait times and A-CDM data via ACRIS; smaller airports often have no API at all. An open-source platform could act as an ACRIS-compatible data hub for smaller airports that lack native capability.
- **Security evolution:** Most aviation APIs still use API keys for authentication. OAuth 2.0 with JWT is emerging as the preferred approach per NIST SP 800-53 guidance, but full adoption across the industry is incomplete. New builds should implement OAuth 2.0 from inception.
- **GDPR and PNR fragmentation:** Passenger name record (PNR) data flows between ground handlers, airlines, and border agencies are subject to overlapping national data protection laws. IATA is lobbying ICAO for harmonisation. Platform architects should implement data minimisation and purpose-limitation controls to future-proof against tightening regulations.
