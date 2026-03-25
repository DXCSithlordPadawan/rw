# EW-SIIS — Electronic Warfare Signal Intelligence & Identification System
**Version:** 1.1  
**Classification:** Restricted / Mission Critical  
**Date:** 2026-03-25  
**Author:** Iain Reid (Project Architect)  

---

## Overview

EW-SIIS is a mission-critical middleware system that processes raw RF pulse data, identifies hostile and friendly emitters, and manages the lifecycle of Threat Libraries (Mission Data Files — MDF) under strict sovereign security standards.

It bridges the gap between raw hardware sensor data and pilot-level situational awareness by providing:

- High-throughput PDW (Pulse Descriptor Word) de-interleaving at ≥1,000,000 pps
- Emitter identification against encrypted, versioned MDF databases
- A 4-state threat state machine (Search → Acquisition → Track → Launch)
- FIPS 140-3 compliant cryptography with emergency Zeroize capability
- Role-Based Access Control (RBAC) with 5 defined roles
- WORM-compliant audit logging

---

## Compliance Standards

| Standard | Coverage |
|---|---|
| FIPS 140-3 | AES-256 encryption for all data at rest |
| NIST SP 800-53 | Access control (AC-2), audit (AU-9), encryption (SC-28), sanitisation (MP-6) |
| DISA STIG | No default credentials; all secrets via environment; full audit trail |
| CIS Benchmark Level 2 | Least privilege; non-root container; no world-readable files |
| IEEE 802.11 | Referenced in signal band classification |
| JSP 939 | Defence modelling & simulation policy alignment |
| JSP 936 | Defence simulation standards alignment |

---

## RBAC Roles

| Role | Permissions |
|---|---|
| `EW-ANLYST` | Read/Write Threat Database; Read SIGINT logs |
| `EW-ENGR` | Full system configuration; HiTL simulations; build sign-off |
| `FW-SEC` | Crypto-key management; Audit logging; FIPS compliance |
| `MAINT-TECH` | Physical data port access; data upload; BIT execution |
| `PLT-OP` | Read-only symbols and audio; emergency Zeroize trigger |

---

## Architecture

```mermaid
graph TD
    subgraph Ingestion["Signal Ingestion Layer"]
        PDW[PDW Stream Ingestor]
    end

    subgraph Processing["Signal Processing Layer"]
        DI[De-interleaver Engine]
        PRI[PRI Analyser]
    end

    subgraph EID["Emitter Identification Layer"]
        MDF[MDF Database - AES-256 Encrypted]
        GATE[Gate Matcher / Confidence Scorer]
        SM[State Machine - Search to Launch]
    end

    subgraph Output["Output and Alerting Layer"]
        UI[Status API / Symbol Map]
        AUDIO[Audio Cue Dispatcher]
        WORM[WORM Audit Logger]
    end

    subgraph Security["Security and Admin Layer"]
        RBAC[RBAC Enforcer]
        ZERO[Zeroize Controller]
        CRYPTO[Crypto Key Manager - FIPS 140-3]
    end

    PDW --> DI
    DI --> PRI
    PRI --> GATE
    MDF --> GATE
    GATE --> SM
    SM --> UI
    SM --> AUDIO
    SM --> WORM
    RBAC --> MDF
    RBAC --> ZERO
    CRYPTO --> MDF
    ZERO --> CRYPTO
```

---

## Project Structure

```
ew-siis/
├── src/
│   └── ew_siis/
│       ├── __init__.py
│       ├── main.py                    # FastAPI app entry point
│       ├── config.py                  # Settings / environment management
│       ├── ingestion/
│       │   ├── __init__.py
│       │   └── pdw_ingestor.py        # FR-1: PDW ingestion
│       ├── processing/
│       │   ├── __init__.py
│       │   ├── de_interleaver.py      # FR-2, FR-3: De-interleaving
│       │   └── pri_analyser.py        # PRI computation
│       ├── eid/
│       │   ├── __init__.py
│       │   ├── gate_matcher.py        # FR-5: Gate matching / confidence
│       │   ├── state_machine.py       # FR-7: Threat state transitions
│       │   └── mdf_repository.py      # FR-4, FR-6: MDF CRUD
│       ├── security/
│       │   ├── __init__.py
│       │   ├── crypto.py              # SR-1: AES-256 FIPS 140-3
│       │   ├── zeroize.py             # SR-2: Zeroize command
│       │   └── rbac.py                # SR-3: Role enforcement
│       ├── alerting/
│       │   ├── __init__.py
│       │   ├── symbol_mapper.py       # FR-8: EID symbol mapping
│       │   └── audio_dispatcher.py    # FR-8: Warble/chirp cues
│       ├── audit/
│       │   ├── __init__.py
│       │   └── worm_logger.py         # UAT-SEC-01: WORM audit trail
│       └── api/
│           ├── __init__.py
│           ├── routes_status.py       # Status / situational awareness
│           ├── routes_mdf.py          # MDF management endpoints
│           └── routes_admin.py        # Admin / crypto / zeroize
├── tests/
│   ├── conftest.py
│   ├── test_de_interleaver.py
│   ├── test_gate_matcher.py
│   ├── test_state_machine.py
│   ├── test_rbac.py
│   ├── test_crypto.py
│   └── test_zeroize.py
├── data/
│   └── mdf_seed/                      # Encrypted seed MDF data
├── docs/
│   ├── ARCHITECTURE.md
│   ├── USER_GUIDE.md
│   ├── API_GUIDE.md
│   ├── SECURITY_COMPLIANCE.md
│   ├── RACI.md
│   ├── RBAC.md
│   ├── MAINTENANCE.md
│   ├── DEPLOYMENT.md
│   └── UI_GUIDE.md
├── container/
│   └── Containerfile                  # Podman container build (not Docker)
├── pyproject.toml
├── project_progress.md
└── README.md
```

---

## Sprint Summary

| Sprint | Focus | Status |
|---|---|---|
| Sprint 1 | Foundations — scaffold, RBAC, crypto, zeroize, WORM audit | 🔴 Not Started |
| Sprint 2 | Signal Processing — PDW ingestion, de-interleaving, PRI analysis | 🔴 Not Started |
| Sprint 3 | EID & State Machine — MDF repository, gate matcher, state machine | 🔴 Not Started |
| Sprint 4 | API Layer & Alerting — FastAPI routes, symbol mapper, audio dispatcher | 🔴 Not Started |
| Sprint 5 | Docs, Containerisation & Compliance — full docs suite, Podman build | 🔴 Not Started |

---

## Key Performance Indicators

| KPI | Target |
|---|---|
| ID Accuracy | > 98% match rate against MDF parameters |
| Processing Latency | < 50ms from RF pulse detection to MFD symbol display |
| Pulse Throughput | ≥ 1,000,000 pulses per second |
| Zeroize Time | ≤ 1 second from command to unrecoverable state |
| Compliance Pass Rate | 100% on DISA STIG and FIPS 140-3 audits |

---

## Open Design Questions (Awaiting Decision)

| ID | Question | Default Assumption |
|---|---|---|
| G-1 | PDW transport protocol (UDP / TCP / in-memory) | Async UDP socket |
| G-2 | MDF persistent store technology | SQLite + SQLCipher |
| G-3 | Zeroize scope (key-only vs key + DB overwrite) | Key destruction + DB file zero-overwrite + unlink |
| G-4 | Audio dispatcher backend (hardware / simulation) | Simulation backend (tone generation) |
| G-5 | FIPS 140-3 OpenSSL provider availability in target environment | Wrapped abstraction; backend swappable |
| G-6 | HiTL simulation interface scope | Stub interface only in Sprint 1 |
| G-7 | MDF schema versioning and migration strategy | Schema version field + migration utility |

---

## Getting Started

> **Prerequisites:** Python 3.11+, Podman, OpenSSL with FIPS provider (air-gapped environment)

```bash
# Clone / extract the repository
cd ew-siis

# Install dependencies
pip install -e ".[dev]"

# Run tests
pytest

# Start the API (development)
python -m ew_siis.main
```

---

## Documentation Index

| Document | Location |
|---|---|
| Architecture | `docs/ARCHITECTURE.md` |
| User Guide | `docs/USER_GUIDE.md` |
| API Guide | `docs/API_GUIDE.md` |
| Security & Compliance | `docs/SECURITY_COMPLIANCE.md` |
| RACI Matrix | `docs/RACI.md` |
| RBAC Roles | `docs/RBAC.md` |
| Maintenance Guide | `docs/MAINTENANCE.md` |
| Deployment Guide | `docs/DEPLOYMENT.md` |
| UI Guide | `docs/UI_GUIDE.md` |

---

## Sources & References

- PRD: `rwr_prd.md` — EW-SIIS v1.1, Iain Reid, 2026-03-25
- FIPS 140-3: https://csrc.nist.gov/publications/detail/fips/140/3/final
- NIST SP 800-53 Rev 5: https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
- DISA STIG: https://public.cyber.mil/stigs/
- CIS Benchmarks: https://www.cisecurity.org/cis-benchmarks/
- JSP 939: https://www.gov.uk/government/publications/defence-policy-for-modelling-and-simulation-jsp-939
- JSP 936: https://assets.publishing.service.gov.uk/media/6735fc89f6920bfb5abc7b62/JSP936_Part1.pdf
