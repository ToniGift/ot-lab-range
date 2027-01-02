# OT Lab Range — OT Network Security Monitoring, Asset Inventory and Intrusion Detection System

Created by Anthony Afonughe / ToniGift.

OT Lab Range is an original, educational OT/ICS security portfolio project. Simulated conveyor, clean-water, and chemical plants will run inside an isolated lab. **OT Asset Inventory** will discover and list plant assets passively. **OT Range Attack Simulator** will run authorised attack scenarios. **OT Passive Detection Engine**, Zeek, and Suricata will detect activity. **OT Lab Range Dashboard** will show assets, plant status, alerts, timelines, and evidence.

## Current status

| Area | Status |
| --- | --- |
| Planning and README | **Complete** |
| MVP implementation | **In progress** |
| Real OT equipment | **Excluded** |
| Production use | **Excluded** |
| Automatic blocking or real-equipment shutdown | **Excluded** |
| Metrics, screenshots, and detection claims | **Not measured until real runs** |

The repository is being built phase by phase. A design, rule, or planned command is not presented as working until it has been run, tested, and supported by evidence.

## Problem and objectives

Industrial protocols such as Modbus TCP often assume that anything reachable is trusted. A source may read process values or issue writes without authentication, while ordinary IT monitoring may not understand the process consequence. This project makes that problem observable in a controlled simulation.

Objectives:

- Build original Python simulated plants and an original **OT Range Attack Simulator**.
- Build **OT Asset Inventory** for passive asset discovery, communication relationships, and change alerts.
- Build **OT Passive Detection Engine** rules for source, scan, write, frequency, setpoint, unknown-asset, and process events.
- Build **OT Lab Range Dashboard** views for assets, plant state, alerts, timelines, and evidence.
- Compare local Python detection with Zeek, Suricata, and later ELK/OpenSearch workflows.
- Produce reproducible evidence without claiming production protection or compliance.

## Safety boundary

These rules are non-negotiable:

- Simulated plants only, in an isolated authorised lab.
- No real OT equipment, production use, or real safety-system control.
- No automatic blocking and no shutdown of real equipment.
- The attack simulator targets only `localhost` or private lab IPs from an explicit allowlist.
- Public IPs are refused.
- Real network interfaces are refused by default.
- Asset inventory is passive first; active discovery is allowed only against the lab allowlist.
- One simulated plant uses Modbus port 502 at a time; local tests use high ports.
- A6 flood simulation is rate-limited and capped by time and packet count.
- A13 safety-system tampering is simulation and demonstration only.
- Status is labelled **planned**, **in progress**, **built**, or **tested**.
- Metrics, screenshots, detections, and completion are not claimed until real evidence exists.

## Architecture

```mermaid
flowchart LR
    A[OT Range Attack Simulator] --> P[Simulated Plants]
    H[HMI / SCADA Normal Operator] --> P
    P --> T[Passive Sensor: Zeek / Suricata]
    T --> I[OT Asset Inventory]
    T --> D[OT Passive Detection Engine]
    D --> S[SQLite / ELK or OpenSearch]
    I --> S
    S --> B[OT Lab Range Dashboard / Evidence]
    V[VirtualBox internal networks, zones and conduits] -. later .-> P
    F[pfSense segmentation] -. later .-> V
```

The intended MVP data path is:

```text
Simulated PLC/SCADA traffic
        -> passive sensor
        -> OT Asset Inventory and OT Passive Detection Engine
        -> SQLite event store
        -> OT Lab Range Dashboard and evidence
```

VirtualBox internal networks, zones, conduits, and pfSense are later isolation and segmentation stages. The sensor remains passive and does not issue control writes.

## Simulated plants

### `conveyor-packaging-plant` — **Phase 1 target**

Planned simulated registers `40020–40029` cover motor run, speed setpoint, actual speed, photo-eye count, reject gate, emergency-stop state, and alarm state. The HMI will provide start, stop, speed, and status views. The plant will use a one-second process loop and a high Modbus test port during local development.

### `clean-water-tank-plant` — **Phase 2 target**

Planned simulated registers `40001–40010` cover level, pump, inlet and outlet valves, high and low alarms, and level setpoint. The HMI will show level and equipment state. Tests will verify that the level rises and falls and that alarms respond to simulated conditions.

### `chemical-dosing-plant` — **Phase 9 target**

Planned simulated fields cover dosing pump, tank level, pH, temperature, dosing setpoint, and alarm state. It is a later safe simulation; no real chemical equipment or process is involved.

## Original project systems

| System | Responsibility | Status |
| --- | --- | --- |
| **OT Range Attack Simulator** | Original Python CLI for allowlisted, dry-run-first attack scenarios and JSON evidence | **Planned** |
| **OT Asset Inventory** | Passive asset and communication inventory from logs, pcaps, and simulator traffic | **Planned** |
| **OT Passive Detection Engine** | Original Python rules and event normalisation | **Planned** |
| **OT Lab Range Dashboard** | Streamlit assets, plant status, alerts, timelines, and evidence views | **Planned** |

Third-party tools such as Zeek, Suricata, Wireshark, ELK/OpenSearch, VirtualBox, pfSense, and protocol libraries will be credited separately. No third-party attack-tool code will be copied into this project.

## OT Asset Inventory

**OT Asset Inventory** will start with passive discovery from Zeek `conn`/Modbus logs, packet captures, and simulator traffic. Active scans are optional lab-only exercises against the allowlist.

### Asset fields

The planned SQLite asset record includes:

`asset_id`, `name`, `type`, `IP`, `MAC` when available in the lab, `protocol`, `port`, simulated vendor/model, simulated firmware, Purdue level, zone, owner, criticality, `first_seen`, `last_seen`, approved master, communication partners, and risk notes.

Asset types include PLC, HMI, sensor, workstation, and firewall. Modbus TCP and its port are recorded explicitly.

### Inventory features

- Known asset list.
- New or unknown device alert.
- Unauthorised Modbus master alert.
- Asset IP or protocol change alert.
- Communication-flow data for HMI → conveyor PLC, HMI → clean-water PLC, and attacker → PLC blocked or detected.
- CSV and JSON inventory export.
- Dashboard asset table with zone, Purdue-level, and criticality filters.
- Comparison of passive inventory with A1/A2 active-scan results.

## Attack catalogue

All scenarios are simulated and allowlist-protected. The status column is intentionally conservative.

| ID | Name | Target | Method | Simulated effect | Inventory impact | Detection | MITRE ATT&CK for ICS | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A1 | `network-discovery` | Lab network | Discover allowlisted lab hosts | Finds simulated endpoints | New communication candidate | Discovery pattern | T0846 | **Planned** |
| A2 | `modbus-scan` | Simulated PLCs | Query allowlisted Modbus units/registers | Maps test address space | Adds protocol/partner evidence | Scan threshold | T0846 | **Planned** |
| A3 | `passive-sniffing` | Lab traffic | Capture authorised lab packets | No process change | Enriches passive records | Capture and flow evidence | T0842 | **Planned** |
| A4 | `mitm-simulation` | VM lab path | Simulate an authorised lab intermediary | Demonstrates altered path | Communication-path change | ARP/path anomaly | T0830 | **Planned** |
| A5 | `replay-attack-simulation` | Simulated PLC | Replay captured lab request | Repeats a test command | Repeated partner activity | Replay cadence/write rule | T0831 | **Planned** |
| A6 | `dos-flood-simulation` | Lab-only target | Capped, rate-limited flood | Simulated availability stress | Connection-rate change | Flood threshold | T0814 | **Planned; lab-only** |
| A7 | `unauthorised-setpoint-write` | Clean-water plant | Write an allowlisted test setpoint | Changes simulated setpoint | Unknown/unapproved master or write | Unauthorised write/setpoint rule | T0836 | **Planned** |
| A8 | `conveyor-stop` | Conveyor plant | Issue a simulated stop command | Stops simulated conveyor | Command and partner change | Stop outside maintenance window | T0813 | **Planned** |
| A9 | `hmi-manipulation-simulation` | HMI/process model | Alter simulated displayed state | Misleads the simulated operator | HMI relationship evidence | Process/HMI anomaly | T0832 | **Planned** |
| A10 | `historian-tampering-simulation` | Test history | Alter simulated records only | Changes lab evidence fixture | Data-integrity change | Evidence integrity check | T1565.001 | **Planned** |
| A11 | `logic-download-simulation` | Simulated PLC | Demonstrate a test logic change | Changes simulated logic state | PLC change event | Program-change rule | T0843 | **Planned** |
| A12 | `firmware-tampering-simulation` | Simulated device | Demonstrate a firmware-state event | Changes simulated metadata only | Firmware field change | Asset-change alert | T0839 | **Planned** |
| A13 | `safety-system-tampering-simulation` | Simulated safety layer | Demonstrate a test interlock change | Changes simulation state only | Criticality/risk change | Safety-state alert | T0878 | **Planned; demonstration only** |
| A14 | `credential-abuse-simulation` | Lab identity fixture | Use a test credential in the lab | Simulated access event | Owner/source relationship change | Identity/source rule | T0859 | **Planned** |

The exact technique mapping will be reviewed against MITRE ATT&CK for ICS when each scenario is implemented. A mapping is not evidence that the underlying scenario is built.

## Detection plan

### OT Passive Detection Engine rules

The local detector will begin with fixtures and simulator events, then consume Zeek and Suricata outputs.

- Unauthorised source or master issuing a Modbus write.
- Modbus function codes 5, 6, 15, and 16 from a source that is not the approved HMI/master.
- Unsafe or out-of-window setpoint changes.
- Conveyor stop outside a maintenance window.
- Scan patterns and high address diversity.
- Flood threshold with capped rate and duration.
- Write activity from an unknown asset.
- Asset IP, protocol, or communication-partner changes.
- Normal HMI traffic should remain below alert thresholds.

### Evidence sources

- Python detector fixtures.
- Zeek `conn` and Modbus/ICSNPP logs.
- Suricata alerts and packet metadata.
- Wireshark/tshark review.
- Simulator event logs and before/after register values.
- SQLite and later ELK/OpenSearch records.

## Exercises

1. **Asset inventory baseline:** discover the simulated conveyor, clean-water plant, HMI, and sensor.
2. **First detection:** run A7 against the clean-water setpoint and investigate the alert.
3. **Conveyor stop:** run A8 and compare plant state, alert, and asset communication evidence.
4. **Unknown device:** introduce a new allowlisted attacker IP and verify the inventory alert.
5. **MITM/replay:** run A4/A5 in the isolated lab and compare path and replay evidence.
6. **Scan and flood:** run A1/A2/A6 with scan limits and flood caps.
7. **Full incident:** discovery → scan → unknown asset → setpoint write → conveyor stop → detection → report.

## Tooling

Python, `pymodbus`, Wireshark/tshark, Zeek, Suricata, ELK/OpenSearch later, VirtualBox, pfSense later, SQLite, Streamlit, and pytest.

## Evidence rules

Every completed exercise must retain the evidence needed to reproduce the claim:

- packet capture where applicable;
- raw and normalised logs;
- asset inventory CSV/JSON;
- screenshots only after they are actually produced;
- before/after simulated register values;
- alert details and source evidence;
- an event timeline;
- test output and limitations;
- metrics only after they have been measured from real runs.

## How to run the MVP

The MVP is not yet a verified runnable release. The planned Phase 1 flow is:

1. Create a Python virtual environment and install the pinned requirements.
2. Start `conveyor-packaging-plant` on a high local Modbus port.
3. Start its simulated HMI in the same isolated local lab.
4. Run the OT Range Attack Simulator in dry-run mode against the allowlist.
5. Require explicit confirmation for a simulated write or stop command.
6. Save JSON evidence, before/after registers, and test output.
7. Run pytest and record the result before describing the phase as tested.

Verified commands will be added here after Phase 1 is implemented and tested. Until then, do not treat this section as a working runbook.

## Phased roadmap

Only phases with real tests and evidence may be marked built or tested.

### Phase 0 — Repository foundation, README, and LICENSE (**In progress**)

Target structure:

```text
plants/ simulator/ hmi/ attacks/ inventory/ detection/
dashboard/ evidence/ docs/ tests/
```

Add requirements, `.gitignore`, allowlist configuration examples, MIT License attribution, README status rules, and initial tests. The requested folders and tests are not claimed complete until they exist and run.

### Phase 1 — `conveyor-packaging-plant` MVP (**Planned**)

Build the Python Modbus conveyor PLC, registers `40020–40029`, one-second logic, HMI start/stop/speed/status, emergency-stop simulation, and high test port. Acceptance requires that it runs, HMI speed works, emergency stop is simulated, and tests pass.

### Phase 2 — `clean-water-tank-plant` (**Planned**)

Build the Python Modbus clean-water PLC, registers `40001–40010`, level/pump/valves/alarms/setpoint, HMI, level rise/fall behavior, and tests.

### Phase 3 — OT Range Attack Simulator (**Planned**)

Build the original Python CLI with allowlist enforcement, public-IP refusal, real-interface refusal by default, dry-run mode, write confirmation, and JSON before/after evidence. Implement A1, A2, A5, A6, A7, and A8 first.

### Phase 4 — OT Asset Inventory (**Planned**)

Build passive inventory from simulator, Zeek, pcap, and log fixtures; SQLite `assets` and `communications` tables; known/new/unknown asset alerts; unauthorised-master and changed-asset alerts; CSV/JSON export; and communication-flow data.

### Phase 5 — OT Passive Detection Engine (**Planned**)

Implement fixture-first rules for unauthorised writes, Modbus function codes, unsafe setpoints, conveyor stops outside maintenance, scan patterns, capped flood thresholds, and unknown-asset writes. Add MITRE mappings and tests before Zeek/Suricata integration.

### Phase 6 — Dashboard and evidence (**Planned**)

Build Streamlit views for assets and filters, communication flows, conveyor and clean-water status, alerts, timelines, before/after values, and exercise pass/fail evidence.

### Phase 7 — VirtualBox zones and segmentation (**Planned**)

Create OT, HMI, SOC, and Attacker zones with pfSense conduits. Allow HMI traffic, block the attacker by default, keep the sensor passive, and retain logs/screenshots proving the segmentation behavior.

### Phase 8 — Zeek, Suricata, and ELK/OpenSearch (**Planned**)

Add Zeek Modbus/ICSNPP parsing, Suricata rules, ELK/OpenSearch storage, detector comparison, and inventory generation from real Zeek logs. Claims require A2, A7, A8, and unknown-asset evidence.

### Phase 9 — Chemical dosing plant and remaining catalogue (**Planned**)

Build the safe chemical-dosing simulation and implement A3, A4, and A9–A14 as controlled simulations with explicit status, tests, detection behavior, and limitations.

### Phase 10 — Full incident, evaluation, and portfolio release (**Planned**)

Produce Exercise 7 incident reporting, asset inventory before/during/after, MITRE mapping, measured metrics, screenshots or GIFs only if actually produced, CI results, and a versioned release only when the evidence supports it.

## Progress tracker

- [ ] Phase 0 repository structure, requirements, allowlist examples, tests, README, and LICENSE
- [ ] Phase 1 conveyor plant runs on a high test port with HMI and tests
- [ ] Phase 2 clean-water plant runs with level, pump, valves, alarms, HMI, and tests
- [ ] Phase 3 attack simulator enforces safety boundaries and produces JSON evidence
- [ ] Phase 4 passive OT Asset Inventory stores assets/communications and exports CSV/JSON
- [ ] Phase 5 detection fixtures alert on A2/A7/A8/unknown asset without alerting on normal HMI traffic
- [ ] Phase 6 dashboard displays assets, flows, plants, alerts, timeline, and exercise evidence
- [ ] Phase 7 zones and pfSense segmentation are proven with logs/screenshots
- [ ] Phase 8 Zeek/Suricata/ELK or OpenSearch evidence is integrated
- [ ] Phase 9 chemical plant and remaining A1–A14 catalogue are tested honestly
- [ ] Phase 10 full incident report, measured evaluation, CI, and portfolio release

## Limitations

The plants are simulations and cannot establish the safety, reliability, or compliance of a real OT environment. Passive monitoring cannot infer intent from every approved source, and blocked traffic may never reach the sensor. Parser coverage, simulated process fidelity, baseline size, and local-only evidence are limitations that must be recorded with each result.

## References

- [MITRE ATT&CK for ICS](https://attack.mitre.org/matrices/ics/)
- [NIST SP 800-82 Rev. 3](https://csrc.nist.gov/pubs/sp/800/82/r3/final)
- [Zeek ICSNPP](https://github.com/cisagov/icsnpp)
- IEC 62443: zones, conduits, security levels, and foundational requirements
- Wireshark/tshark, Suricata, VirtualBox, pfSense, Streamlit, SQLite, pytest, and `pymodbus` documentation

## Licence and credits

This project is original work by Anthony Afonughe / ToniGift. It is licensed under the MIT License. People may copy and modify the project only while keeping the copyright and licence notice. Third-party tools and references remain subject to their own licences and are credited separately.
