# OT Lab Range — OT Network Security Monitoring, Asset Inventory and Intrusion Detection System

Created by Anthony Afonughe / ToniGift. This is an original, simulated-only OT security engineering programme for building a lab, evidence, and consulting knowledge.

## What this proves

The project is designed to demonstrate how to model conveyor, clean-water, and later chemical-dosing processes; inventory OT assets passively; simulate authorised lab scenarios; detect Modbus activity; and explain engineering decisions with evidence. It does not claim to protect real OT, certify compliance, or replace a production assessment.

```mermaid
flowchart LR
    A[OT Range Attack Simulator] --> P[Simulated Plants]
    H[Normal HMI / SCADA Operator] --> P
    P --> S[Passive Sensor: Zeek / Suricata]
    S --> I[OT Asset Inventory]
    S --> D[OT Passive Detection Engine]
    I --> DB[SQLite / ELK later]
    D --> DB
    DB --> V[OT Lab Range Dashboard / Evidence]
    Z[VirtualBox zones and conduits] -. planned .-> P
    F[pfSense segmentation] -. planned .-> Z
```

## Plants and main scenarios

| Plant or scenario | Purpose | Status |
| --- | --- | --- |
| `conveyor-packaging-plant` | Modbus conveyor, HMI, speed/setpoint, stop and emergency-stop simulation | **Planned** |
| `clean-water-tank-plant` | Level, pump, valves, alarms, setpoint and HMI simulation | **Planned** |
| `chemical-dosing-plant` | Later dosing, pH, temperature and alarm simulation | **Planned** |
| A1 network discovery | Find allowlisted simulated lab assets | **Planned** |
| A2 Modbus scan | Map allowlisted Modbus units and registers | **Planned** |
| A7 unauthorised setpoint write | Test write detection and asset context | **Planned** |
| A8 conveyor stop | Test process-command detection and response evidence | **Planned** |

## Current status

| Status label | Meaning | Current state |
| --- | --- | --- |
| Planned | Defined but not built or evidenced | Most lab components |
| In progress | Actively being built or documented | Five-month programme planning |
| Implemented | Present in the repository | Documentation foundation only |
| Tested | Implemented and supported by reproducible evidence | None claimed yet |

## Safety boundary

The lab is simulated only and isolated to an authorised environment. It uses no real OT equipment, has no production use, performs no automatic blocking, and cannot shut down real equipment. The attack simulator will allow only `localhost` or private lab IPs from an explicit allowlist, refuse public IPs, refuse real network interfaces by default, and use passive asset inventory before any lab-only active scan. One simulated plant uses Modbus port 502 at a time; local tests use high ports. Flood simulations are rate-limited and capped.

Full January–May roadmap: [docs/ROADMAP.md](docs/ROADMAP.md).

Operating manual: [docs/MANUAL.md](docs/MANUAL.md).

Engineering case studies: [engineering-case-studies/README.md](engineering-case-studies/README.md).

The SentinelOT Platform 3D design is a separate consulting-demo proof. This repository documents the connection only; it does not rebuild that platform. `sentinelot.com` is a separate consulting firm, so a future commercial consulting use requires a rename/trademark check.

If you find this lab helpful, please add a star ⭐

## Licence and credit

This project is original work by Anthony Afonughe / ToniGift and is licensed under the MIT License. Copies and modifications must retain the copyright and licence notice. Third-party tools are credited separately and remain subject to their own licences.
