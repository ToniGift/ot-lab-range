# OT Lab Range Architecture

## Purpose

This document explains the lab as a system. The components are intentionally separated so a learner can explain what creates traffic, what observes it, what stores it, and what presents the evidence.

The architecture is **planned** unless a section is explicitly marked implemented or tested.

## End-to-end flow

```mermaid
flowchart LR
    O[Normal HMI / SCADA operator] --> P[Simulated plants]
    A[OT Range Attack Simulator] --> P
    P --> N[Passive network sensor]
    N --> I[OT Asset Inventory]
    N --> D[OT Passive Detection Engine]
    I --> DB[(SQLite event store)]
    D --> DB
    DB --> W[OT Lab Range Dashboard]
    DB --> E[Evidence: logs / JSON / reports]
```

### Explain it simply

1. A simulated plant behaves like a small process with registers, state, and alarms.
2. The normal HMI represents an authorised operator.
3. The OT Range Attack Simulator creates controlled lab traffic against an allowlisted simulated target.
4. The passive sensor observes traffic without sending control commands.
5. OT Asset Inventory identifies assets and communication relationships.
6. OT Passive Detection Engine turns suspicious patterns into alerts.
7. SQLite stores normalised events and alerts locally.
8. The dashboard and evidence files help a person investigate and explain what happened.

## Main components

| Component | What it does | What it must not do | Status |
| --- | --- | --- | --- |
| `conveyor-packaging-plant` | Simulates a conveyor PLC/process and HMI | Control real equipment | **Planned** |
| `clean-water-tank-plant` | Simulates level, pump, valve, alarm, and setpoint behavior | Represent a real water plant | **Planned** |
| `chemical-dosing-plant` | Later simulates dosing, pH, temperature, and alarms | Represent real chemical safety | **Planned** |
| OT Range Attack Simulator | Runs allowlisted simulated scenarios and saves JSON evidence | Target public IPs or real interfaces | **Planned** |
| OT Asset Inventory | Builds passive asset and communication records | Scan outside the lab allowlist | **Planned** |
| OT Passive Detection Engine | Evaluates events against documented rules | Auto-block or shut down a process | **Planned** |
| OT Lab Range Dashboard | Presents assets, plant state, alerts, and timelines | Invent metrics or evidence | **Planned** |
| Zeek / Suricata | Provides passive network evidence and rule comparison | Act as a safety system | **Planned** |

## Plant-to-system relationship

```text
HMI / normal operator ──┐
                        ├── Modbus TCP ── simulated PLC/process
Attack Simulator ───────┘                         │
                                                 └── process state and alarms
```

The important learning loop is:

```text
network action → simulated process effect → passive observation → alert → evidence → explanation
```

## Planned lab zones

| Zone | Role | Typical contents | Status |
| --- | --- | --- | --- |
| OT | Process network | Simulated PLCs and plants | **Planned** |
| HMI | Operator network | Simulated HMI and approved master | **Planned** |
| SOC | Monitoring network | Sensor, inventory, detector, dashboard | **Planned** |
| Attacker | Authorised test network | Attack simulator for lab exercises | **Planned** |

VirtualBox internal networks and pfSense conduits are later phases. The intended rule is that the HMI path is explicitly allowed, while attacker-to-OT traffic is blocked by default and opened only for a controlled test.

## Data objects

- **Asset:** identity, type, IP, protocol, port, zone, Purdue level, owner, criticality, and first/last seen.
- **Communication:** source, destination, protocol, port, direction, and observation time.
- **Event:** raw or normalised observation from a simulator, pcap, Zeek, or Suricata.
- **Alert:** detector decision, rule, severity, source evidence, and related asset.
- **Evidence bundle:** logs, JSON, registers, screenshots, timeline, test output, and limitations.

## Explainability questions

For every diagram or result, be able to answer:

1. What asset generated this traffic?
2. Was the source approved for that action?
3. What did the simulated process do?
4. What evidence did the sensor observe?
5. Which rule or control responded?
6. What remains invisible or unverified?

## SentinelOT Platform integration

The integration target is your **SentinelOT Platform**, the separate 3D visualisation platform at [sentinelot-platform-site.vercel.app](https://sentinelot-platform-site.vercel.app/).

```text
OT Lab Range simulated plants
        ↓
OT Asset Inventory + OT Passive Detection Engine
        ↓
Integration adapter or agreed API contract
        ↓
SentinelOT Platform
        ↓
3D plant state, assets, alerts, timeline, and evidence view
```

The lab remains the source of truth for simulated plant state, Modbus traffic, asset records, alerts, and attack timelines. SentinelOT Platform should consume lab-generated data rather than static or fabricated demo data. The integration is **Planned** and has not been tested or claimed as working.
