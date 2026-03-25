# Product Requirements Document (PRD): EW-SIIS v1.1
**Project Title:** Electronic Warfare Signal Intelligence & Identification System (EW-SIIS)  
**Date:** March 25, 2026  
**Classification:** Restricted / Mission Critical  
**Standard Compliance:** FIPS 140-3, NIST 800-53, DISA STIG, IEEE 802.11 
**Author:** Iain Reid (Project Architect) 

---

## 1. Executive Summary
The **EW-SIIS** is a mission-critical middleware solution designed to process raw RF pulse data, identify hostile/friendly emitters, and manage the lifecycle of Threat Libraries (Mission Data Files) under strict sovereign security standards. It bridges the gap between raw hardware sensor data and pilot-level situational awareness.

---

## 2. Functional Requirements

### 2.1 Signal Processing & De-interleaving
* **FR-1:** The system shall ingest raw Pulse Descriptor Words (PDWs) including Frequency, ToA (Time of Arrival), Pulse Width, and Amplitude.
* **FR-2:** The system shall implement a de-interleaving algorithm to sort pulses into discrete "Emitter Streams" based on Frequency and Pulse Repetition Interval (PRI).
* **FR-3:** The system shall support a minimum pulse density of 1,000,000 pulses per second (pps) to handle saturated electronic environments.

### 2.2 Emitter Identification (EID) Logic
* **FR-4:** The system shall compare Emitter Streams against a localized Mission Data File (MDF) database.
* **FR-5:** The system shall assign a confidence score to threat IDs based on "Gate Matching" (Frequency $\pm$ Margin of Error).
* **FR-6:** The system shall support multi-national EID libraries (USA, NATO, Russia, China) to ensure global interoperability and threat recognition.

### 2.3 State Machine & Alerting
* **FR-7:** Threats shall transition through four distinct states: **Search** $\rightarrow$ **Acquisition** $\rightarrow$ **Track** $\rightarrow$ **Launch**.
* **FR-8:** Visual symbols (EID Mapping) and auditory tones (Warbles/Chirps) shall be triggered based on State Machine transitions.

---

## 3. Data Requirements (Artifacts)

### 3.1 Mission Data File (MDF) Schema
The system requires an encrypted database containing the following parameters per threat:
* **Platform ID:** (e.g., Su-35, F-16, S-400)
* **Frequency Range:** Lower/Upper bounds in MHz (e.g., 9200 - 9600 MHz).
* **PRI Characteristics:** Stable, Jittered, or Staggered patterns.
* **UI Mapping:** Specific Symbol ID and Audio Frequency Cues.

### 3.2 Global Radar & Band Directory
A reference table mapping Country of Origin to specific Radar Bands (L, S, C, X, Ku) to facilitate ambiguity resolution and cross-platform identification.

---

## 4. Security & Compliance

### 4.1 Cryptography
* **SR-1:** All data-at-rest must be encrypted using **FIPS 140-3** validated AES-256 modules.
* **SR-2:** The system must support a "Zeroize" command to instantly wipe cryptographic keys and MDF data in the event of platform compromise.

### 4.2 Access Control (RBAC)
* **SR-3:** Implementation of Role-Based Access Control as follows:
    * **EW-ANLYST:** Read/Write to Threat Database; Read SIGINT logs.
    * **EW-ENGR:** Full system configuration, HiTL simulations, and build sign-off.
    * **FW-SEC:** Crypto-key management, Audit logging, and FIPS compliance.
    * **MAINT-TECH:** Physical data port access, data upload, and BIT execution.
    * **PLT-OP:** Read-only interface for symbols and audio; emergency Zeroize trigger.

---

## 5. Technical Stack & Logic

### 5.1 Algorithm Simulation (Python Reference)
```python
import collections

def de_interleave(pulse_stream, threat_library):
    bins = collections.defaultdict(list)
    results = []
    # Binning by Frequency
    for pulse in pulse_stream:
        bins[pulse['freq']].append(pulse['toa'])
    # Identifying PRI and ID
    for freq, toas in bins.items():
        if len(toas) < 2: continue
        avg_pri = sum(toas[i+1]-toas[i] for i in range(len(toas)-1)) / (len(toas)-1)
        # Match against MDF
        for name, specs in threat_library.items():
            if abs(freq - specs["freq"]) < 10 and abs(avg_pri - specs["pri"]) < 0.1:
                results.append({"ID": name, "Freq": freq, "PRI": avg_pri})
    return results
```
## 6. Maintenance & Governance (RACI)

To ensure the integrity of the Mission Data Files (MDF) and the security of the electronic warfare suite, the following **RACI Matrix** defines the roles and responsibilities for system upkeep and threat library updates.

| Activity | Intel Analyst | EW Engineer | Security Admin | Maint Tech |
| :--- | :---: | :---: | :---: | :---: |
| **SIGINT Data Entry** | **R** | **C** | **I** | **I** |
| **Threat Parameter Approval** | **C** | **A** | **C** | **I** |
| **MDF Coding & Validation** | **C** | **R** | **A** | **I** |
| **Encryption Key Management** | **I** | **I** | **A/R** | **I** |
| **Hardware-in-the-Loop (HiTL) Testing** | **I** | **R** | **C** | **C** |
| **Aircraft Data Load (Flight Line)** | **I** | **I** | **C** | **R** |
| **System Sanitize / Zeroize Audit** | **I** | **I** | **A** | **R** |

> **Legend:** > * **R (Responsible):** Perform the task.  
> * **A (Accountable):** Final decision-maker and owner of the outcome.  
> * **C (Consulted):** Provide input or expertise.  
> * **I (Informed):** Updated on progress or completion.


## 7. User Acceptance Testing (UAT) & Tactical Validation

### 7.1 De-interleaving Verification
UAT-DI-01: System must successfully bin pulses for 3+ simultaneous emitters at 500k pps with 0% drop rate.
UAT-DI-02: System must maintain identification despite $\pm$ 5% PRI jitter.

### 7.2 Security Response
UAT-SEC-01: Unauthorized data upload attempts must be blocked and logged to the WORM audit trail.
UAT-SEC-02: "Zeroize" command must render the MDF unrecoverable within 1 second.

## 8. Success Metrics (KPIs)
ID Accuracy: > 98% matching against defined MDF parameters.
Processing Latency: < 50ms from RF pulse detection to MFD symbol display.
Compliance: 100% pass rate on DISA STIG and FIPS 140-3 audits.
