# OT Lab Range — OT Network Security Monitoring and Intrusion Detection System

An educational, authorized, simulated OT/ICS security range for learning passive network monitoring, Modbus detection, and incident-evaluation workflows.

**Status:** planning complete; MVP build in progress. This project is simulated only: it uses no real OT equipment, makes no claim of production readiness, and does not auto-block traffic or shut down a process.

## Problem

OT networks often rely on trusted, unauthenticated industrial protocols. A reachable Modbus TCP device may accept reads and writes without proving who sent them, while conventional IT monitoring may miss process-specific behavior. The lab is intended to make those risks observable in a controlled environment and to practice detection without actively changing the control network.

## Objectives

- Build a passive sensor and detection workflow for simulated OT traffic.
- Establish a Modbus TCP baseline before testing detection rules.
- Detect unauthorized sources, writes, scans, unusual request frequency, and suspicious setpoint changes.
- Provide evidence for evaluating detection rate, false positives, and alert latency.
- Document segmentation, monitoring, and response concepts using MITRE ATT&CK for ICS, IEC 62443, and NIST SP 800-82.

## Scope

### Included

- A simulated PLC/SCADA process using Modbus TCP.
- Passive packet capture and protocol-aware inspection.
- Detection rules and a local SQLite event store.
- A Streamlit dashboard for reviewing traffic, alerts, and evaluation results.
- Lab-only attack simulations such as unauthorized writes, address scans, high-frequency requests, and setpoint changes.
- A VM/Docker-friendly deployment path with pfSense segmentation and a planned Zeek/ELK monitoring option.

### Excluded

- Real PLCs, SCADA systems, plants, or safety systems.
- Production deployment, compliance certification, or claims of protection against real incidents.
- Inline packet modification, automatic blocking, emergency shutdown, or process control.
- Destructive testing outside the isolated lab.

## Simulated architecture

```text
Simulated PLC/SCADA
        │  Modbus TCP
        ▼
Passive sensor (no control writes)
        ▼
Detection engine
        ▼
SQLite event and alert store
        ▼
Streamlit dashboard
```

The broader lab plan retains pfSense zones and conduits for segmentation, with Zeek/ELK as an optional network-monitoring path. The current MVP remains focused on a passive sensor, detection engine, SQLite, and dashboard. See [docs/UPGRADE_PLAN.md](docs/UPGRADE_PLAN.md) for the existing VM architecture, attack catalogue, Zeek/ELK plan, and framework mappings.

## Technologies

Python · Wireshark · Modbus TCP · Suricata · Streamlit · SQLite · Virtual machines and Docker

Zeek/ELK and pfSense remain part of the planned lab architecture where they support passive monitoring, segmentation, and later evaluation. They are not represented here as completed MVP capabilities.

## Build phases

### Week 1 — Lab and baseline

- Stand up the simulated PLC/SCADA endpoint in an isolated VM or Docker network.
- Capture representative Modbus TCP traffic with a passive sensor.
- Establish normal sources, function codes, registers, request frequency, and expected setpoints.

### Week 2 — Detection rules

Implement and test rules for:

- unauthorized source or master;
- Modbus write activity;
- address-space or register scans;
- abnormal request frequency;
- suspicious or unauthorized setpoint changes.

### Week 3 — Dashboard and evaluation

- Build the Streamlit views for baseline traffic, alerts, and rule evidence.
- Store normalized events and alert outcomes in SQLite.
- Run repeatable simulated scenarios and document tests, limitations, and evaluation results.

## Deliverables

- Isolated simulated PLC/SCADA Modbus TCP lab.
- Passive sensor and captured baseline traffic.
- Detection engine with documented rules and test cases.
- SQLite schema for events, alerts, and evaluation outcomes.
- Streamlit dashboard for investigation and review.
- Evaluation report covering results, false positives, latency, limitations, and reproducibility.
- Updated lab documentation aligned with the existing pfSense, Zeek/ELK, MITRE ATT&CK for ICS, IEC 62443, and NIST SP 800-82 plan.

## Success criteria

Success will be measured after the MVP is built and tested; no performance metrics are claimed yet.

- Detection rate for each simulated scenario, including unauthorized source, write, scan, frequency, and setpoint cases.
- False-positive rate against the Week 1 baseline.
- Alert latency from observed traffic to dashboard-visible alert.
- Repeatability across documented test runs.
- Clear evidence that the sensor is passive and that no auto-block or shutdown action occurs.

## Risks and mitigation

| Risk | Mitigation |
| --- | --- |
| Simulated traffic does not represent every OT environment | State assumptions, keep scenarios reproducible, and document coverage gaps. |
| Baseline is too narrow or changes over time | Capture multiple normal runs and version the baseline assumptions. |
| False positives make alerts unusable | Tune thresholds against normal traffic and report trade-offs rather than hiding them. |
| The lab is accidentally exposed to a real network | Use isolated VM/Docker networks, pfSense default-deny rules, and explicit bind-address checks. |
| Passive monitoring is mistaken for prevention | Label the sensor and dashboard clearly; keep blocking and shutdown out of scope. |
| Protocol or parser limitations hide activity | Retain packet evidence, use Wireshark for review, and record blind spots in the evaluation. |

## Future work

- Add simulated OPC UA and S7comm traffic and corresponding detection coverage.
- Export alerts to a SIEM.
- Add an asset inventory and approved-master registry.
- Expand protocol-aware monitoring and compare the local detection path with Zeek/ELK and Suricata workflows.
- Continue mapping exercises to MITRE ATT&CK for ICS, IEC 62443 zones/conduits and foundational requirements, and NIST SP 800-82 guidance.

## Safety and authorization

Run all simulations inside isolated virtual or container networks. Never expose a simulator or generated traffic to equipment, networks, or systems you do not own or have explicit authorization to test. This repository does not control real OT and does not provide an automatic safety response.

## License

Original work in this repository is under the MIT License (see [LICENSE](LICENSE)). That license does not cover third-party tools.
