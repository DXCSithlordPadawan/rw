# EW-SIIS — Project Progress Tracker
**Project:** Electronic Warfare Signal Intelligence & Identification System (EW-SIIS) v1.1  
**Architect:** Iain Reid  
**Tracking Started:** 2026-03-25  
**Classification:** Restricted / Mission Critical  

---

## Status Key

| Symbol | Meaning |
|---|---|
| 🔴 | Not Started |
| 🟡 | In Progress |
| 🟢 | Complete |
| ⛔ | Blocked |
| ⚠️ | Needs Review |

---

## Overall Sprint Status

| Sprint | Title | Status | Started | Completed |
|---|---|---|---|---|
| Sprint 1 | Foundations — Scaffold, Security Core | 🔴 Not Started | — | — |
| Sprint 2 | Signal Processing — PDW, De-interleaving, PRI | 🔴 Not Started | — | — |
| Sprint 3 | EID & State Machine | 🔴 Not Started | — | — |
| Sprint 4 | API Layer & Alerting | 🔴 Not Started | — | — |
| Sprint 5 | Docs, Containerisation & Compliance | 🔴 Not Started | — | — |

---

## Sprint 1 — Foundations & Security Core

**Goal:** Project scaffold, RBAC, FIPS 140-3 crypto, WORM audit logger, Zeroize skeleton.  
**Status:** 🔴 Not Started

### Tasks

| ID | Task | File(s) | PRD Ref | Status | Notes |
|---|---|---|---|---|---|
| S1-01 | Project scaffold & `pyproject.toml` | `pyproject.toml` | — | 🔴 | Python 3.11+, FastAPI, Pydantic, cryptography |
| S1-02 | Application config module | `src/ew_siis/config.py` | — | 🔴 | Env-based settings via `pydantic-settings` |
| S1-03 | Package `__init__.py` files | All packages | — | 🔴 | Version string in root `__init__.py` |
| S1-04 | RBAC enforcer — 5 roles | `src/ew_siis/security/rbac.py` | SR-3 | 🔴 | EW-ANLYST, EW-ENGR, FW-SEC, MAINT-TECH, PLT-OP |
| S1-05 | AES-256 crypto module (FIPS 140-3) | `src/ew_siis/security/crypto.py` | SR-1 | 🔴 | Abstracted backend; OpenSSL FIPS provider |
| S1-06 | Zeroize controller | `src/ew_siis/security/zeroize.py` | SR-2, UAT-SEC-02 | 🔴 | Key wipe + DB zero-overwrite + unlink ≤1s |
| S1-07 | WORM audit logger | `src/ew_siis/audit/worm_logger.py` | UAT-SEC-01 | 🔴 | Append-only; no delete/overwrite allowed |
| S1-08 | FastAPI app entry point stub | `src/ew_siis/main.py` | — | 🔴 | Wires middleware, RBAC, routes |
| S1-09 | Unit tests — RBAC | `tests/test_rbac.py` | SR-3 | 🔴 | All 5 roles; permission matrix coverage |
| S1-10 | Unit tests — crypto | `tests/test_crypto.py` | SR-1 | 🔴 | Encrypt/decrypt round-trip; wrong-key failure |
| S1-11 | Unit tests — zeroize | `tests/test_zeroize.py` | SR-2 | 🔴 | Timing ≤1s; unrecoverable post-wipe |
| S1-12 | `tests/conftest.py` | `tests/conftest.py` | — | 🔴 | Shared fixtures; temp dirs; mock crypto keys |
| S1-13 | HiTL simulation stub interface | `src/ew_siis/security/hitl_stub.py` | RACI G-6 | 🔴 | Interface only; no implementation |

### Sprint 1 Acceptance Criteria

- [ ] All 5 RBAC roles enforce correct permission boundaries
- [ ] AES-256 encrypt/decrypt round-trip passes with correct key
- [ ] Zeroize completes within 1 second (timed test)
- [ ] Post-zeroize: MDF data is unrecoverable (file absent or zero-filled)
- [ ] WORM logger rejects any attempt to modify or delete existing entries
- [ ] `pytest` passes with ≥ 80% coverage on security modules
- [ ] `bandit` security scan: zero high-severity findings

---

## Sprint 2 — Signal Processing Engine

**Goal:** PDW ingestion, de-interleaving at target density (1M pps), PRI analysis.  
**Status:** 🔴 Not Started

### Tasks

| ID | Task | File(s) | PRD Ref | Status | Notes |
|---|---|---|---|---|---|
| S2-01 | PDW Pydantic data models | `src/ew_siis/ingestion/pdw_ingestor.py` | FR-1 | 🔴 | Freq, ToA, PulseWidth, Amplitude |
| S2-02 | Async UDP socket PDW ingestor | `src/ew_siis/ingestion/pdw_ingestor.py` | FR-1, G-1 | 🔴 | asyncio UDP; configurable port |
| S2-03 | Frequency binning de-interleaver | `src/ew_siis/processing/de_interleaver.py` | FR-2 | 🔴 | defaultdict bin by frequency |
| S2-04 | PRI analyser (stable / jittered / staggered) | `src/ew_siis/processing/pri_analyser.py` | FR-2 | 🔴 | Classify PRI pattern type |
| S2-05 | Throughput validation (1M pps) | `tests/test_de_interleaver.py` | FR-3 | 🔴 | Performance test with synthetic data |
| S2-06 | Unit tests — de-interleaver | `tests/test_de_interleaver.py` | UAT-DI-01 | 🔴 | 3+ simultaneous emitters at 500k pps; 0% drop |
| S2-07 | Unit tests — PRI jitter tolerance | `tests/test_de_interleaver.py` | UAT-DI-02 | 🔴 | ±5% PRI jitter; correct identification |

### Sprint 2 Acceptance Criteria

- [ ] PDW ingestor correctly parses all 4 PDW fields
- [ ] De-interleaver correctly bins 3+ simultaneous emitters with 0% drop at 500k pps
- [ ] PRI jitter of ±5% does not cause identification failure
- [ ] System sustains ≥1,000,000 pulses per second in throughput test
- [ ] `pytest` passes with ≥ 80% coverage on processing modules

---

## Sprint 3 — EID & State Machine

**Goal:** Encrypted MDF repository, gate matcher with confidence scoring, 4-state threat state machine.  
**Status:** 🔴 Not Started

### Tasks

| ID | Task | File(s) | PRD Ref | Status | Notes |
|---|---|---|---|---|---|
| S3-01 | MDF schema design (versioned) | `src/ew_siis/eid/mdf_repository.py` | FR-4, G-7 | 🔴 | Platform ID, Freq range, PRI, UI mapping, schema_version |
| S3-02 | Encrypted MDF repository (SQLite + SQLCipher) | `src/ew_siis/eid/mdf_repository.py` | FR-4, SR-1, G-2 | 🔴 | AES-256 at rest; RBAC gated |
| S3-03 | Multi-national library seed data | `data/mdf_seed/` | FR-6 | 🔴 | USA, NATO, Russia, China entries |
| S3-04 | Gate matcher with confidence score | `src/ew_siis/eid/gate_matcher.py` | FR-5 | 🔴 | Freq ± margin; PRI ± margin; score 0.0–1.0 |
| S3-05 | 4-state threat state machine | `src/ew_siis/eid/state_machine.py` | FR-7 | 🔴 | Search → Acquisition → Track → Launch |
| S3-06 | Symbol mapper stub | `src/ew_siis/alerting/symbol_mapper.py` | FR-8 | 🔴 | Maps state + EID to symbol ID |
| S3-07 | Audio dispatcher stub | `src/ew_siis/alerting/audio_dispatcher.py` | FR-8 | 🔴 | Simulation backend; warble/chirp tone gen |
| S3-08 | Unit tests — gate matcher | `tests/test_gate_matcher.py` | FR-5 | 🔴 | Confidence score accuracy; ambiguity cases |
| S3-09 | Unit tests — state machine | `tests/test_state_machine.py` | FR-7 | 🔴 | All state transitions; invalid transition rejection |
| S3-10 | MDF schema migration utility | `src/ew_siis/eid/mdf_repository.py` | G-7 | 🔴 | Upgrade older schema_version entries |

### Sprint 3 Acceptance Criteria

- [ ] MDF repository stores and retrieves entries with AES-256 encryption verified
- [ ] Gate matcher achieves >98% ID accuracy against seed MDF data
- [ ] All 4 state transitions fire correctly; invalid transitions are rejected
- [ ] Symbol mapper returns correct symbol ID for each state/EID combination
- [ ] Audio dispatcher fires correct simulated tone for each state transition
- [ ] `pytest` passes with ≥ 80% coverage on EID modules

---

## Sprint 4 — API Layer & Alerting

**Goal:** FastAPI REST endpoints for status, MDF management, admin/crypto; full alerting outputs.  
**Status:** 🔴 Not Started

### Tasks

| ID | Task | File(s) | PRD Ref | Status | Notes |
|---|---|---|---|---|---|
| S4-01 | Status API route (PLT-OP read-only) | `src/ew_siis/api/routes_status.py` | SR-3 | 🔴 | GET /status; GET /threats |
| S4-02 | MDF CRUD API (EW-ANLYST / EW-ENGR) | `src/ew_siis/api/routes_mdf.py` | SR-3 | 🔴 | GET/POST/PUT/DELETE /mdf |
| S4-03 | Admin API (FW-SEC / EW-ENGR) | `src/ew_siis/api/routes_admin.py` | SR-3 | 🔴 | POST /admin/zeroize; GET /admin/audit |
| S4-04 | RBAC middleware integration | `src/ew_siis/main.py` | SR-3 | 🔴 | Role enforcement on all routes |
| S4-05 | Request/response logging to WORM | `src/ew_siis/audit/worm_logger.py` | UAT-SEC-01 | 🔴 | All privileged actions logged |
| S4-06 | Integration tests — end-to-end pipeline | `tests/` | — | 🔴 | PDW in → threat state out |
| S4-07 | Integration tests — RBAC on all routes | `tests/` | SR-3 | 🔴 | Verify 401/403 for wrong roles |
| S4-08 | Unauthorised upload block + audit log | `src/ew_siis/api/routes_mdf.py` | UAT-SEC-01 | 🔴 | Attempt blocked; WORM entry written |

### Sprint 4 Acceptance Criteria

- [ ] All API endpoints enforce correct RBAC roles (correct 401/403 responses)
- [ ] Unauthorized data upload is blocked and generates a WORM audit entry
- [ ] Zeroize API call completes within 1 second and renders MDF unrecoverable
- [ ] End-to-end test: PDW stream → de-interleave → EID → state machine → status API
- [ ] `pytest` passes with ≥ 80% coverage on API modules

---

## Sprint 5 — Documentation, Containerisation & Compliance

**Goal:** Full documentation suite, Podman Containerfile, compliance evidence pack, final UAT.  
**Status:** 🔴 Not Started

### Tasks

| ID | Task | File(s) | PRD Ref | Status | Notes |
|---|---|---|---|---|---|
| S5-01 | Architecture document | `docs/ARCHITECTURE.md` | — | 🔴 | Layers, data flows, Mermaid diagrams |
| S5-02 | User Guide | `docs/USER_GUIDE.md` | — | 🔴 | Role-based usage instructions |
| S5-03 | API Guide | `docs/API_GUIDE.md` | — | 🔴 | All endpoints; request/response examples |
| S5-04 | Security & Compliance document | `docs/SECURITY_COMPLIANCE.md` | PRD §4 | 🔴 | FIPS 140-3, NIST, DISA STIG, CIS, JSP |
| S5-05 | RACI Matrix document | `docs/RACI.md` | PRD §6 | 🔴 | From PRD RACI table |
| S5-06 | RBAC Roles document | `docs/RBAC.md` | SR-3 | 🔴 | Role definitions; permission matrix |
| S5-07 | Maintenance Guide | `docs/MAINTENANCE.md` | — | 🔴 | MDF updates; key rotation; log rotation |
| S5-08 | Deployment Guide | `docs/DEPLOYMENT.md` | — | 🔴 | Air-gapped; Podman; env vars |
| S5-09 | UI Guide | `docs/UI_GUIDE.md` | — | 🔴 | Symbol map; audio cue reference |
| S5-10 | Podman Containerfile | `container/Containerfile` | — | 🔴 | Non-root; FIPS OpenSSL; air-gapped |
| S5-11 | DISA STIG / CIS L2 checklist | `docs/SECURITY_COMPLIANCE.md` | PRD §4 | 🔴 | Evidence against each control |
| S5-12 | Final UAT run against all criteria | `tests/` | PRD §7 | 🔴 | UAT-DI-01, UAT-DI-02, UAT-SEC-01, UAT-SEC-02 |

### Sprint 5 Acceptance Criteria

- [ ] All 9 documentation files complete and reviewed
- [ ] Containerfile builds successfully with `podman build`
- [ ] Container runs as non-root user
- [ ] All UAT criteria pass (UAT-DI-01, UAT-DI-02, UAT-SEC-01, UAT-SEC-02)
- [ ] DISA STIG and FIPS 140-3 audit checklist: 100% pass rate

---

## Open Design Questions

| ID | Question | Options | Decision | Decided By | Date |
|---|---|---|---|---|---|
| G-1 | PDW transport protocol | UDP socket / TCP / in-memory | ❓ Pending | — | — |
| G-2 | MDF persistent store | SQLite+SQLCipher / PostgreSQL | ❓ Pending | — | — |
| G-3 | Zeroize scope | Key-only / Key + DB zero-overwrite + unlink | ❓ Pending | — | — |
| G-4 | Audio dispatcher backend | Hardware DAC / Simulation (tone gen) | ❓ Pending | — | — |
| G-5 | FIPS 140-3 OpenSSL availability | Pre-validated OpenSSL / Abstracted wrapper | ❓ Pending | — | — |
| G-6 | HiTL simulation interface scope | Full implementation / Stub only | ❓ Pending | — | — |
| G-7 | MDF schema versioning strategy | Version field + migration util / None | ❓ Pending | — | — |

---

## UAT Test Tracker

| UAT ID | Description | Sprint | Status | Pass/Fail |
|---|---|---|---|---|
| UAT-DI-01 | 3+ simultaneous emitters at 500k pps; 0% drop | Sprint 2 | 🔴 | — |
| UAT-DI-02 | ±5% PRI jitter; correct identification maintained | Sprint 2 | 🔴 | — |
| UAT-SEC-01 | Unauthorised upload blocked and WORM-logged | Sprint 4 | 🔴 | — |
| UAT-SEC-02 | Zeroize renders MDF unrecoverable within 1 second | Sprint 1 | 🔴 | — |

---

## KPI Tracker

| KPI | Target | Current | Sprint |
|---|---|---|---|
| ID Accuracy | > 98% | — | Sprint 3 |
| Processing Latency | < 50ms end-to-end | — | Sprint 4 |
| Pulse Throughput | ≥ 1,000,000 pps | — | Sprint 2 |
| Zeroize Time | ≤ 1 second | — | Sprint 1 |
| DISA STIG / FIPS 140-3 Pass Rate | 100% | — | Sprint 5 |

---

## Change Log

| Date | Version | Changed By | Description |
|---|---|---|---|
| 2026-03-25 | 0.1.0 | Iain Reid | Initial project structure created; README and progress tracker generated |

---

## Blockers & Risks

| ID | Description | Impact | Mitigation | Status |
|---|---|---|---|---|
| R-01 | FIPS 140-3 validated OpenSSL may not be available in target air-gapped env | High | Abstract crypto backend; document requirement for validated binary | 🔴 Open |
| R-02 | PDW transport protocol not yet decided (G-1) | Medium | Default assumption: async UDP socket; swappable via config | 🔴 Open |
| R-03 | Audio dispatcher hardware interface undefined | Low | Simulation backend as default; hardware backend as future extension | 🔴 Open |
| R-04 | HiTL simulation requirements not specified in PRD | Medium | Stub interface in Sprint 1; full spec needed before Sprint 3 | 🔴 Open |
