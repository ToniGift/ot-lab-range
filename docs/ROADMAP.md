# OT Lab Range — January–May 2027 Roadmap

This is the detailed five-month OT Security Engineering programme for the lab and its engineering case studies. It connects simulated plant building, asset inventory, passive detection, segmentation, incident response, and consulting-ready documentation.

## Status rules

| Status | Meaning |
| --- | --- |
| Planned | Defined but not started or not evidenced |
| In progress | Work is actively being built or documented |
| Implemented | Present in the repository or environment |
| Tested | Implemented and supported by reproducible test output or evidence |

No milestone is marked implemented or tested based on design alone. Metrics, screenshots, detection results, and completed claims require real runs.

## Programme dependencies

```text
Foundation
   ↓
Conveyor plant + HMI
   ↓
Clean-water plant + attack simulator
   ↓
Asset inventory
   ↓
Passive detection engine
   ↓
Dashboard and evidence
   ↓
VirtualBox zones + pfSense segmentation
   ↓
Zeek / Suricata / ELK comparison
   ↓
Full incident, evaluation, and portfolio release
```

The chemical-dosing plant and remaining catalogue are intentionally later work. SentinelOT Platform is a separate 3D visualisation target for lab-generated data; this roadmap documents the integration and does not rebuild the platform. SentinelOT remains a separate consulting/business repository.

## January 2027 — Foundation and conveyor MVP

**Context:** light month because of TCM, job, and hackathon commitments. Work begins on 20 January.

| Item | Detail | Status |
| --- | --- | --- |
| Repository foundation | Structure, README, roadmap, MIT License, safety boundary | **In progress** |
| Conveyor plant | `conveyor-packaging-plant` Modbus simulator and HMI | **Planned** |
| Case studies | Begin 20 January, weekly 60–90 minute sessions | **Planned** |

Deliverables:

- `plants/`, `simulator/`, `hmi/`, `attacks/`, `inventory/`, `detection/`, `dashboard/`, `evidence/`, `docs/`, and `tests/` structure.
- Conveyor registers `40020–40029` for motor run, speed setpoint, actual speed, photo-eye count, reject gate, emergency-stop state, and alarm.
- HMI start, stop, speed, and status views.
- Honest documentation and initial tests.

Acceptance criteria: the conveyor runs locally, the HMI start/stop/speed controls are verified, emergency-stop behavior is simulated, and tests pass. Until those checks exist, the milestone remains **Planned**.

## February 2027 — Clean water, attack simulator, and asset inventory

| Item | Detail | Status |
| --- | --- | --- |
| Clean-water plant | `clean-water-tank-plant` with level, pump, valves, alarms, setpoint, and HMI | **Planned** |
| Attack simulator | A1, A2, A7, and A8 with allowlist and JSON evidence | **Planned** |
| Asset inventory | Passive baseline, unknown asset alert, CSV/JSON export | **Planned** |

Deliverables:

- Clean-water registers `40001–40010` and verified level rise/fall behavior.
- **OT Range Attack Simulator** dry-run-first CLI targeting only `localhost` or private allowlisted lab IPs.
- A1 network discovery, A2 Modbus scan, A7 unauthorised setpoint write, and A8 conveyor stop.
- **OT Asset Inventory** baseline for conveyor, clean-water plant, HMI, and sensor.
- JSON before/after evidence and safety-refusal tests.

Acceptance criteria: A7 changes only a simulated setpoint, A8 stops only the simulated conveyor, an unknown lab asset produces an inventory alert, JSON evidence is saved, and safety refusal tests pass.

## March 2027 — Detection and dashboard

| Item | Detail | Status |
| --- | --- | --- |
| Detection engine | Unauthorised source/write, scan, setpoint, conveyor-stop, flood, and unknown-asset rules | **Planned** |
| Dashboard | Assets, plants, alerts, timeline, and before/after views | **Planned** |
| Zeek/Suricata | Start protocol rules and fixture comparison | **Planned** |

Deliverables:

- **OT Passive Detection Engine** fixture-first rules.
- **OT Lab Range Dashboard** Streamlit views with SQLite evidence storage.
- Zeek/Suricata rule work started without claiming production coverage.
- Test fixtures for normal HMI, A2, A7, A8, and unknown asset activity.

Acceptance criteria: normal HMI traffic produces no alert in the tested fixture, A2/A7/A8 produce the expected alerts, the dashboard shows evidence, and fixture tests pass.

## April 2027 — Segmentation and consulting proof

| Item | Detail | Status |
| --- | --- | --- |
| Zones | VirtualBox OT, HMI, SOC, and Attacker zones | **Planned** |
| Conduits | pfSense rules allowing HMI and blocking the attacker by default | **Planned** |
| Engineering practice | IEC 62443 zones/conduits, assessment report template, consulting offer outline | **Planned** |
| Consulting/platform integration | SentinelOT Platform receives lab-generated plant, asset, alert, and timeline data; SentinelOT remains separate | **Planned** |

Acceptance criteria: HMI traffic is allowed, attacker traffic is blocked or detected according to the test, segmentation evidence is saved, the assessment template is usable, and SentinelOT Platform displays verified lab-generated data. The SentinelOT Platform itself is not rebuilt here.

## May 2027 — Full incident, evaluation, and portfolio

| Item | Detail | Status |
| --- | --- | --- |
| Chemical and remaining catalogue | Build if capacity allows; otherwise record the limitation honestly | **Planned** |
| Full incident | Discovery → scan → unknown asset → setpoint → conveyor stop → detection → report | **Planned** |
| Evaluation | Real-run metrics only, evidence review, portfolio polish | **Planned** |
| Release | Versioned release only if acceptance evidence is earned | **Planned** |

Acceptance criteria: an incident report exists, asset inventory is captured before and during the incident, MITRE/IEC/NIST mappings are documented, metrics come from real runs only, and interview/consulting talking points are grounded in evidence.

## Existing lab phase mapping

| Existing phase | Programme month | Dependency | Status |
| --- | --- | --- | --- |
| Foundation | January | None | **In progress** |
| Conveyor plant and HMI | January | Foundation | **Planned** |
| Clean-water plant | February | Conveyor patterns | **Planned** |
| Attack simulator | February | Both plants and safety allowlist | **Planned** |
| OT Asset Inventory | February | Passive traffic and fixtures | **Planned** |
| OT Passive Detection Engine | March | Inventory and attack evidence | **Planned** |
| Dashboard and evidence | March | Inventory and detector events | **Planned** |
| VirtualBox zones/segmentation | April | Stable plant traffic | **Planned** |
| Zeek/Suricata/ELK | March–April | Packet evidence and rules | **Planned** |
| Chemical plant and remaining catalogue | May | Earlier detection workflow | **Planned** |
| Full incident/evaluation | May | All preceding evidence | **Planned** |
| Portfolio polish | May | Honest evaluation results | **Planned** |

## SentinelOT Platform integration plan

The planned integration is a data connection, not a second plant implementation:

1. Define the data contract for plant state, assets, communications, alerts, and timelines.
2. Build an adapter or use an agreed SentinelOT Platform API when the platform interface is confirmed.
3. Send only controlled data produced by the simulated lab.
4. Run A1, A2, A7, and A8 and compare local evidence with the SentinelOT Platform view.
5. Record field mismatches, unavailable fields, failures, and limitations.

Acceptance requires evidence that the displayed plant state, asset, alert, and timeline match the source lab event. Until that evidence exists, the integration remains **Planned**.

## Engineering case-study connection

| Case-study topic | Linked lab phase | Month |
| --- | --- | --- |
| IEC 62443 | Zones and segmentation | April |
| PLC/SCADA security | Conveyor and clean water | January–February |
| Network segmentation | VirtualBox and pfSense | April |
| Risk assessment | OT Asset Inventory | February |
| Incident response | Detection and full incident | March–May |

## Evidence requirements

Each completed milestone must retain the evidence that supports it:

- test output and command context;
- packet captures and raw logs where relevant;
- asset inventory CSV/JSON;
- before/after simulated registers;
- detector alerts and timeline;
- dashboard screenshots only after they exist;
- limitations and blind spots;
- measured metrics only from real runs.

## Safety and scope

All plants and attacks are simulated and restricted to an authorised isolated lab. The attack simulator refuses public IPs and real interfaces by default. Asset inventory is passive first. There is no automatic blocking, no production deployment, and no real process shutdown.
