# GitHub Milestones and Issues — Prepared Text

This document prepares milestone and issue text for later manual creation. It does not create GitHub milestones or issues.

## Milestones

### January 2027 — Foundation + conveyor MVP

**Description:** Establish the repository structure, README, roadmap, licence, safety boundary, simulated conveyor plant, HMI, and initial case studies.

**Acceptance:** Conveyor runs locally; HMI start/stop/speed behavior is verified; emergency-stop simulation exists; tests pass; documentation is honest.

### February 2027 — Clean water + attack simulator + asset inventory

**Description:** Build the clean-water plant, original OT Range Attack Simulator A1/A2/A7/A8, and passive OT Asset Inventory baseline.

**Acceptance:** A7 and A8 affect only simulated targets; unknown asset alert and CSV/JSON export work; JSON evidence and safety-refusal tests exist.

### March 2027 — Detection + dashboard

**Description:** Build the OT Passive Detection Engine, Streamlit dashboard, SQLite evidence path, and initial Zeek/Suricata rules.

**Acceptance:** Normal HMI fixture has no alert; A2/A7/A8 alert as designed; dashboard evidence and fixture tests exist.

### April 2027 — Segmentation + consulting proof

**Description:** Build VirtualBox OT/HMI/SOC/Attacker zones, pfSense conduits, IEC 62443 case evidence, assessment template, consulting offer outline, and the planned SentinelOT Platform data contract.

**Acceptance:** HMI is allowed, attacker behavior is blocked or detected as designed, segmentation evidence exists, and the SentinelOT Platform integration contract is documented without rebuilding the platform. Live integration remains untested until evidence exists.

### May 2027 — Full incident + evaluation + portfolio

**Description:** Run the full incident, add chemical/remaining scenarios if capacity allows, evaluate only with real evidence, and polish the portfolio.

**Acceptance:** Incident report, asset timeline, framework mapping, measured metrics where available, and honest limitations exist. Release is optional and earned by evidence.

## Issue templates

### Issue: conveyor plant MVP

**Labels:** `phase-1`, `plant`, `documentation`

**Deliverables:** Python Modbus simulator, registers `40020–40029`, one-second process loop, HMI start/stop/speed/status, emergency-stop simulation, high test port, tests, and case-study links.

**Dependencies:** Foundation structure and safety allowlist.

**Acceptance criteria:** Local run, HMI behavior, emergency-stop simulation, and passing tests are evidenced.

### Issue: clean-water plant

**Labels:** `phase-2`, `plant`, `documentation`

**Deliverables:** Registers `40001–40010`, level, pump, valves, alarms, setpoint, HMI, and tests.

**Dependencies:** Conveyor patterns and shared safety boundary.

**Acceptance criteria:** Level rises/falls in simulation, alarms respond, and tests pass.

### Issue: OT Range Attack Simulator A1/A2/A7/A8

**Labels:** `phase-3`, `safety`, `attack-simulation`

**Deliverables:** Allowlist, public-IP refusal, real-interface refusal, dry-run, confirmation, JSON before/after evidence, and safety tests.

**Dependencies:** Conveyor and clean-water plants.

**Acceptance criteria:** Scenarios target only allowed simulated endpoints and produce reproducible evidence.

### Issue: OT Asset Inventory baseline

**Labels:** `phase-4`, `inventory`, `risk`

**Deliverables:** Passive assets and communications tables, unknown-asset alert, approved-master alert, changed-asset alert, CSV/JSON export, and flow data.

**Dependencies:** Simulator traffic or fixtures.

**Acceptance criteria:** Baseline contains simulated conveyor, clean-water, HMI, and sensor; an unknown lab asset is visible; exports are tested.

### Issue: OT Passive Detection Engine

**Labels:** `phase-5`, `detection`, `tests`

**Deliverables:** Fixture-first rules for normal HMI, A2, A7, A8, unknown asset, scan, write, setpoint, and flood thresholds.

**Dependencies:** Inventory and attack evidence.

**Acceptance criteria:** Expected fixtures alert and normal HMI does not, supported by test output.

### Issue: dashboard and evidence

**Labels:** `phase-6`, `dashboard`, `evidence`

**Deliverables:** Streamlit asset, plant, alert, timeline, before/after, and pass/fail views.

**Dependencies:** Inventory and detection event schema.

**Acceptance criteria:** Dashboard views show actual stored evidence, not placeholders represented as completed work.

### Issue: VirtualBox and pfSense segmentation

**Labels:** `phase-7`, `segmentation`, `iec-62443`

**Deliverables:** OT/HMI/SOC/Attacker zones, conduits, allowed HMI path, default-deny attacker path, passive sensor, and evidence.

**Dependencies:** Stable plant traffic and sensor placement.

**Acceptance criteria:** Allowed and blocked/detected flows are verified and recorded.

### Issue: Zeek, Suricata, and ELK/OpenSearch comparison

**Labels:** `phase-8`, `zeek`, `suricata`

**Deliverables:** Protocol rules, log ingestion, detector comparison, and inventory from actual Zeek logs.

**Dependencies:** Packet evidence and local detection rules.

**Acceptance criteria:** A2/A7/A8/unknown-asset activity is traceable through logs and dashboard evidence.

### Issue: chemical plant and remaining catalogue

**Labels:** `phase-9`, `plant`, `safety`

**Deliverables:** Safe chemical-dosing simulation and A3/A4/A9–A14 documentation, tests, detection, and limitations.

**Dependencies:** Earlier plant, simulator, inventory, and detection patterns.

**Acceptance criteria:** Every claimed scenario has a status and evidence; unfinished work is explicitly left planned.

### Issue: full incident and portfolio evaluation

**Labels:** `phase-10`, `incident-response`, `portfolio`

**Deliverables:** Full incident report, asset timeline, framework mapping, real-run metrics, case studies, CI, and optional release.

**Dependencies:** All earlier evidence paths.

**Acceptance criteria:** Report and talking points are grounded in actual tests and clearly state limitations.
