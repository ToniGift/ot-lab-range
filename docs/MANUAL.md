# OT Lab Range Operating Manual

This manual explains how to work through the simulated OT Security Engineering programme. It is an operating guide, not evidence that the components already exist.

## 1. Purpose and status

The lab connects simulated plants, authorised attack scenarios, passive asset inventory, passive detection, dashboard evidence, segmentation, and engineering case studies.

Use these status labels consistently:

- **Planned:** described but not built or evidenced.
- **In progress:** actively being built or documented.
- **Implemented:** present in the repository or environment.
- **Tested:** implemented and supported by reproducible output or evidence.

Never convert a design into a tested claim without running the relevant check.

## 2. Safety rules

- Use simulated plants only inside an isolated authorised lab.
- Do not connect the simulator or generated traffic to real OT or production networks.
- Keep automatic blocking, real process shutdown, and real safety-system control out of scope.
- Allow the attack simulator to target only `localhost` or private lab IPs from an explicit allowlist.
- Refuse public IPs and real network interfaces by default.
- Perform passive asset inventory before any active scan.
- Permit active scans only against the lab allowlist.
- Run one simulated plant on Modbus port 502 at a time; use high ports for local tests.
- Rate-limit and cap all flood simulations by duration and packet count.
- Record limitations and blind spots with every result.

## 3. Programme documents

- [README.md](../README.md) — concise repository home page.
- [ROADMAP.md](ROADMAP.md) — January–May 2027 programme, dependencies, deliverables, and acceptance criteria.
- [Engineering case studies](../engineering-case-studies/README.md) — weekly 60–90 minute engineering practice starting 20 January 2027.
- [GitHub milestones and issues](github-milestones-and-issues.md) — prepared text only; create external tracking items separately when authorised.

## 4. Weekly working method

For each weekly session:

1. Select the current roadmap milestone and linked case study.
2. Read the acceptance criteria before making changes.
3. Keep the work inside the isolated simulation boundary.
4. Build the smallest useful slice.
5. Run the relevant test or manual verification.
6. Save logs, pcaps, inventory exports, register values, alerts, and screenshots only when they actually exist.
7. Update the case-study status and lessons learned.
8. Mark the roadmap item tested only when the evidence supports it.

## 5. January kickoff — starting 20 January

January is a short and intentionally light month. The first target is the conveyor MVP, not the entire programme.

### Session 1 — 20 January

- Confirm the repository structure and safety boundary.
- Read the conveyor plant acceptance criteria.
- Create the initial case-study notes for PLC/SCADA security.
- Decide the high local Modbus test port.

### Sessions 2–3

- Implement the smallest simulated conveyor process slice.
- Define registers `40020–40029`.
- Add HMI start, stop, speed, and status behavior.
- Add emergency-stop simulation.

### Session 4

- Run local checks.
- Record before/after simulated values and test output.
- Update the case study with implementation and validation notes.
- Leave unfinished work marked planned or in progress.

January acceptance requires a locally running simulated conveyor, verified HMI controls, emergency-stop simulation, and passing tests.

## 6. Plant workflow

### Conveyor packaging plant

Build and verify motor run, speed setpoint, actual speed, photo-eye count, reject gate, emergency-stop state, and alarm behavior. Keep the plant on a high local port during development.

### Clean-water tank plant

Build and verify level, pump, inlet/outlet valves, high/low alarms, setpoint, and HMI behavior. Confirm level rise/fall behavior before connecting attack or inventory workflows.

### Chemical-dosing plant

Treat this as a later safe simulation. Document dosing pump, tank level, pH, temperature, setpoint, and alarm behavior without implying real chemical-process safety.

## 7. Attack simulator workflow

The **OT Range Attack Simulator** is dry-run-first:

1. Load the explicit allowlist.
2. Reject public IPs and real interfaces.
3. Confirm the target is a simulated plant.
4. Run discovery or scan in read-only mode first.
5. Require explicit confirmation for a simulated write or stop.
6. Apply rate and time caps to flood simulation.
7. Save JSON evidence with target, scenario, timestamp, before/after values, and result.

Start with A1, A2, A7, and A8. Add other scenarios only after the safety tests and evidence path are working.

## 8. Asset inventory workflow

**OT Asset Inventory** is passive first:

1. Ingest simulator traffic, Zeek logs, packet captures, or test fixtures.
2. Normalise asset identity, type, IP, protocol, port, zone, Purdue level, owner, criticality, and first/last seen.
3. Record communication partners and approved masters.
4. Alert on new/unknown assets, unauthorised masters, and IP/protocol changes.
5. Export CSV/JSON for evidence and case-study review.
6. Compare passive results with A1/A2 only when the active scan is allowlisted.

## 9. Detection workflow

The **OT Passive Detection Engine** begins with fixtures, then consumes Zeek and Suricata results:

- normal HMI traffic should establish the baseline;
- A2 should produce scan evidence;
- A7 should produce an unauthorised-write/setpoint alert;
- A8 should produce an out-of-window stop alert;
- unknown-asset writes should link inventory and detection evidence;
- flood rules should use a documented, capped threshold.

The passive sensor observes and records. It does not block packets or shut down a process.

## 10. Evidence checklist

For each tested exercise, retain:

- command and environment context;
- packet capture where relevant;
- raw and normalised logs;
- asset inventory CSV/JSON;
- before/after simulated registers;
- alert details and source evidence;
- timeline;
- dashboard screenshot only if actually produced;
- test output;
- limitations and missed detections;
- measured metrics only from real runs.

## 11. SentinelOT Platform integration

The target for lab data is **SentinelOT Platform**, the separate 3D visualisation platform. **SentinelOT** remains the separate consulting/business repository.

The intended flow is:

```text
Simulated Plants
      ↓
OT Asset Inventory + OT Passive Detection Engine
      ↓
Integration adapter or agreed API
      ↓
SentinelOT Platform
      ↓
3D plant state, assets, alerts, timeline, and evidence
```

The lab must remain the source of truth. Do not replace lab-generated events with static demo data. The integration is **Planned**, not implemented or tested.

When the SentinelOT Platform interface is available, use this validation workflow:

1. Start one simulated plant inside the safety boundary.
2. Capture the local plant state, asset record, alert, and timeline.
3. Send the approved lab-generated data through the adapter/API.
4. Compare the SentinelOT Platform display with the local evidence.
5. Record matching fields, missing fields, failures, and latency.
6. Save the comparison as integration evidence.

Do not claim integration success until this comparison has been run.

## 12. Framework and consulting notes

Case studies may map observed work to IEC 62443, NIST SP 800-82, and MITRE ATT&CK for ICS. These mappings support learning and communication; they do not certify a real system.

SentinelOT Platform is a separate consulting-demo proof and the planned visualisation target for lab-generated data. Do not rebuild it in this repository. `sentinelot.com` is a separate consulting firm; perform a rename/trademark check before using this project for commercial global consulting.

## 12. Completion rule

At the end of each month, report:

- what is planned;
- what is in progress;
- what is implemented;
- what is tested and the evidence supporting it;
- what was deferred;
- what remains unsafe or unverified.

The May outcome is a successful, evidence-backed portfolio milestone—not a claim that the simulated lab is a production OT security product.
