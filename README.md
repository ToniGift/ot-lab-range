# OT Lab Range — OT Network Security Monitoring and Intrusion Detection System

An educational, authorized, simulated OT/ICS security range for learning passive network monitoring, Modbus detection, segmentation, and incident-evaluation workflows. This README is the canonical project plan.

## Status and honesty boundary

| Area | Status |
| --- | --- |
| Planning and documentation | **Complete** |
| MVP implementation | **In progress** |
| Real OT equipment or production deployment | **Excluded** |
| Automatic blocking or process shutdown | **Excluded** |
| Detection metrics and screenshots | **Not yet measured or produced** |

The project is simulated only. It uses no real OT equipment, makes no production-readiness or compliance claim, and does not auto-block traffic, alter packets inline, or shut down a process. Every capability below is explicitly marked **Complete**, **In progress**, or **Planned**; a plan or design is not presented as a working implementation.

## Problem

OT networks often rely on trusted, unauthenticated industrial protocols. A reachable Modbus TCP device may accept reads and writes without proving who sent them, while conventional IT monitoring may miss process-specific behavior. This range makes those risks observable in an isolated environment and practices passive detection without changing the control network.

## Objectives

- **In progress:** build a passive sensor and detection workflow for simulated OT traffic.
- **Planned:** establish a Modbus TCP baseline before testing detection rules.
- **Planned:** detect unauthorized sources, writes, scans, unusual request frequency, and suspicious setpoint changes.
- **Planned:** provide evidence for detection rate, false-positive rate, alert latency, and repeatability.
- **Planned:** document segmentation, monitoring, and response concepts using MITRE ATT&CK for ICS, IEC 62443, and NIST SP 800-82.

## Scope

### Included

- **Planned:** a simulated PLC/SCADA process using Modbus TCP.
- **In progress:** passive packet capture and protocol-aware inspection.
- **Planned:** detection rules and a local SQLite event store.
- **Planned:** a Streamlit dashboard for traffic, alerts, and evaluation results.
- **Planned:** lab-only simulations of unauthorized writes, address scans, high-frequency requests, and setpoint changes.
- **Planned:** VM/Docker deployment with pfSense segmentation and a Zeek/ELK monitoring path.
- **Planned:** learning exercises from Modbus foundations through detection, defence, recovery, and framework mapping.

### Excluded

- Real PLCs, SCADA systems, plants, or safety systems.
- Production deployment, compliance certification, or claims of protection against real incidents.
- Inline packet modification, automatic blocking, emergency shutdown, or process control.
- Destructive testing outside the isolated lab.

## Simulated architecture

The MVP data path is:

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

The planned VM topology adds segmentation around that path:

```text
Engineering / DMZ ── pfSense conduit ── OT zone
       │                                  │
       │                                  ├── simulated PLCs / plants
       │                                  └── passive Monitor VM
       │
IT / attacker zone ── blocked by default ──┘
```

### Planned VM layout

| VM or host | Role | Network | Status |
| --- | --- | --- | --- |
| pfSense | Router and firewall enforcing conduits | All three zones | **Planned** |
| OT-Zone | Simulated PLCs and plants | `intnet-ot` | **Planned** |
| Kali | Authorized lab attack exercises and tooling | `intnet-it` | **Planned** |
| Monitor | Passive Zeek/ELK monitoring and packet evidence | `intnet-ot`, promiscuous mode | **Planned** |
| Host or Docker network | Lightweight MVP execution option | Isolated local network | **In progress** |

### Planned zones and conduits

| Network | Represents | Example subnet | Status |
| --- | --- | --- | --- |
| `intnet-eng` | Engineering / DMZ | `192.168.10.0/24` | **Planned** |
| `intnet-ot` | OT / process zone | `192.168.20.0/24` | **Planned** |
| `intnet-it` | IT / authorized lab attacker | `192.168.30.0/24` | **Planned** |

- **Planned:** Engineering → OT permits only the documented Modbus TCP path on port 502.
- **Planned:** OT → anywhere is blocked; simulated plants do not need outbound access.
- **Planned:** IT → OT is blocked by default, then opened only for a controlled exercise and closed again for the segmentation proof.
- **Planned:** the Monitor VM uses promiscuous mode so passive monitoring can observe OT-zone traffic.

## Technologies

| Technology | Intended use | Status |
| --- | --- | --- |
| Python | Simulated processes, detection logic, and evaluation tooling | **In progress** |
| Modbus TCP | Simulated PLC/SCADA protocol and baseline traffic | **In progress** |
| Wireshark | Packet inspection and evidence review | **Planned** |
| Suricata | Optional protocol-aware IDS comparison | **Planned** |
| Streamlit | Investigation and evaluation dashboard | **Planned** |
| SQLite | Local event, alert, and evaluation store | **Planned** |
| Virtual machines / Docker | Isolated lab execution | **Planned** |
| pfSense | Segmentation and default-deny conduits | **Planned** |
| Zeek / ICSNPP / ELK | Passive OT monitoring, shipping, search, and dashboards | **Planned** |

## Simulated plants and learning path

These are educational process models, not real equipment. Their purpose is to connect a network event to a simulated process consequence.

| Plant or exercise | Learning focus | Status |
| --- | --- | --- |
| Clearwater water tank and booster pump | Read registers, understand scaling, observe pump and level effects | **Planned** |
| Conveyor and VFD thermal model | Relate a speed setpoint write to an overload response | **Planned** |
| Chlorine dosing process | Study setpoints, clamps, interlocks, and recovery reasoning | **Planned** |
| Modbus reconnaissance and device fingerprinting | Identify units, registers, and function codes | **Planned** |
| Network segmentation exercise | Compare permitted, blocked, and detected traffic | **Planned** |
| Detect–defend–recover exercise | Run one simulated incident from alert to restoration | **Planned** |

### Beginner-to-expert progression

1. **Foundations — Planned:** learn Modbus data tables, register scaling, unauthenticated access, and register maps.
2. **One write, one consequence — Planned:** connect a single simulated setpoint write to a simulated process effect.
3. **Safety layers — Planned:** examine how controller-resident clamps and interlocks can fail when the controller is already compromised.
4. **Network attacks and segmentation — Planned:** perform authorized lab-only capture/replay and rogue-master exercises, then prove the conduit blocks them when closed.
5. **Detect, defend, recover — Planned:** write a rule, investigate the alert, contain the simulated source, restore safe simulated values, and document gaps.

## Attack catalogue

All entries are simulated, authorized lab exercises. “Planned” means not claimed as implemented here.

| ID | Exercise | Example ATT&CK for ICS mapping | Status |
| --- | --- | --- | --- |
| A1 | Modbus reconnaissance / device fingerprint | T0846, T0888 | **Planned** |
| A2 | Read process values | T0801 | **Planned** |
| A3 | Single setpoint write | T0836 | **Planned** |
| A4 | Clamp defeat and interlock bypass sequence | T0836, T0878; imperfect fit noted | **Planned** |
| A5 | Simulated sensor or HMI value manipulation | T0832, T0856 | **Planned** |
| A6 | Address-space scan / tag mapping | T0846 | **Planned** |
| A7 | ARP spoof and Modbus capture/replay in the VM lab | T0830, T0831 | **Planned** |
| A8 | Unauthorized master from the IT zone | T0886, T0859 | **Planned** |
| A9 | Repeating hold-write persistence | T0831, T0889 | **Planned** |
| A10 | Mass coil zero or flip | T0813, T0881 | **Planned; lab-only** |
| A11 | Register fuzzing with junk values | T0837, T0831 | **Planned; lab-only** |
| A12 | Second-protocol command against a simulated target | T0855 | **Planned** |
| A13 | Simulated PLC program download or logic change | T0843, T0889 | **Planned; lab-only** |
| A14 | Connection exhaustion / flood | T0814 | **Planned; strictly lab-only** |

Priority is A7 and A8 after segmentation, then A12, then A13. A14 is last and optional because it is disruptive even in a lab and adds less learning value. Do not build exercises that depend on real products or real-world exploitation.

## Detection plan

The detection path is passive. It observes traffic and records evidence; it does not send control writes or enforce a shutdown.

### MVP rules

| Detection case | Evidence | Planned rule |
| --- | --- | --- |
| Unauthorized source / master | Modbus request from an unapproved source | Alert when the source is not in the approved-master set. |
| Unauthorized write | Modbus write function code 5, 6, 15, 16, 22, or 23 | Alert on writes from an unapproved source and record unit, address, and function code. |
| Scan / reconnaissance | Many units, registers, or targets from one source in a short window; device-ID requests | Alert when distinct targets exceed a documented threshold. |
| Abnormal frequency | Repeating identical requests or writes faster than baseline | Alert on cadence outside the normal baseline. |
| Suspicious setpoint change | Write to a configured setpoint register or out-of-range value | Alert and preserve the packet/event evidence for review. |
| Mass write or fuzzing | Burst of writes across many addresses | Alert when source write count or address diversity exceeds threshold. |

### Planned Zeek/ELK path

1. **Planned:** Zeek with ICSNPP Modbus parsing on the Monitor VM.
2. **Planned:** add DNP3, S7comm, EtherNet/IP, BACnet, or other parsers only as protocols are added.
3. **Planned:** ship Zeek JSON logs through Filebeat to Logstash/Elasticsearch and review them in Kibana.
4. **Planned:** retain `.pcap` captures for Wireshark review and repeatable offline analysis.
5. **Planned:** compare the local detection engine with Suricata where protocol coverage is useful.

### Known blind spots

- A malicious write from an approved host may look legitimate to a passive source-based detector.
- A packet stopped by segmentation never reaches the OT sensor, so the sensor cannot alert on it.
- A process-model or HMI manipulation may not appear as a network write.
- Protocol parsers may omit fields or unsupported protocol messages; packet evidence and limitations must be retained.

## Three-week MVP plan

### Week 1 — Lab and baseline (**In progress**)

- **Planned:** stand up the simulated PLC/SCADA endpoint in an isolated VM or Docker network.
- **In progress:** capture representative Modbus TCP traffic with a passive sensor.
- **Planned:** document normal sources, function codes, registers, request frequency, and expected setpoints.
- **Planned:** record the bind addresses, network isolation, and approved-master assumptions.

### Week 2 — Detection rules (**Planned**)

- **Planned:** implement unauthorized source/master detection.
- **Planned:** implement write and setpoint detection.
- **Planned:** implement scan and address-diversity detection.
- **Planned:** implement abnormal-frequency and repeating-write detection.
- **Planned:** create repeatable simulated test cases for each rule.

### Week 3 — Dashboard, evaluation, and tests (**Planned**)

- **Planned:** build Streamlit views for baseline traffic, alerts, rule evidence, and test outcomes.
- **Planned:** store normalized events, alerts, and evaluation results in SQLite.
- **Planned:** run repeatable scenarios and document detection, false positives, latency, and limitations.
- **Planned:** verify that the sensor remains passive and takes no blocking or shutdown action.

## Deliverables

- **Planned:** isolated simulated PLC/SCADA Modbus TCP lab.
- **Planned:** passive sensor and documented baseline capture.
- **Planned:** detection engine with documented rules and test cases.
- **Planned:** SQLite schema for events, alerts, and evaluation outcomes.
- **Planned:** Streamlit investigation and evaluation dashboard.
- **Planned:** VM/Docker deployment notes, pfSense conduit rules, and Zeek/ELK comparison path.
- **Planned:** evaluation report covering results, false positives, latency, limitations, and reproducibility.
- **Complete:** this single canonical project plan, including framework mappings and progress criteria.

## Success criteria

Success will be measured after the MVP is built and tested. No performance metrics, screenshots, or working claims are asserted now.

- **Planned measurement:** detection rate for each simulated unauthorized-source, write, scan, frequency, and setpoint scenario.
- **Planned measurement:** false-positive rate against the Week 1 normal baseline.
- **Planned measurement:** alert latency from observed traffic to dashboard-visible alert.
- **Planned measurement:** repeatability across documented test runs.
- **Planned verification:** packet evidence and dashboard behavior show the sensor is passive and performs no auto-block or shutdown action.

## Defence, response, and recovery

### Defensive controls

| Control | Purpose | Status |
| --- | --- | --- |
| pfSense zones and conduits | Restrict IT/engineering/OT paths with default-deny rules | **Planned** |
| Approved-master allow-list | Limit which source may issue Modbus commands | **Planned** |
| Passive monitoring and alerting | Detect activity that reaches the OT sensor | **In progress** |
| Read-only-by-default exercises | Reduce accidental writes during reconnaissance | **Planned** |
| Protocol-aware inspection | Identify unusual function codes, scans, and writes | **Planned** |
| Change-window procedure | Distinguish approved maintenance from unexpected changes | **Planned** |
| Independent safety discussion | Show why safety should not rely only on a compromised PLC | **Planned** |

### Incident drill (**Planned**)

1. **Detect:** identify an alert for an unauthorized simulated write and record time and source.
2. **Triage:** compare source, destination, function code, register, and baseline evidence.
3. **Contain:** close or restrict the simulated conduit at pfSense; do not claim the passive sensor blocked it.
4. **Recover:** restore simulated setpoints and interlock state through an authorized lab procedure.
5. **Review:** compare packet, detector, and process evidence; record what fired, what was missed, and what control would help.

## Framework alignment

### MITRE ATT&CK for ICS (**Planned mapping**)

Attack exercises are mapped to relevant techniques in the attack catalogue, including discovery, monitor process state, modify parameter, manipulation of control, adversary-in-the-middle, remote services, denial of control, and denial of service. These are educational mappings, not claims that the lab covers every technique.

### IEC 62443 (**Planned practice, not certification**)

- **Zones and conduits:** pfSense separates engineering, OT, and IT networks; the documented Modbus conduit is default-deny everywhere else.
- **FR1 / Identification and Authentication Control:** Modbus has no built-in authentication; approved-master controls are compensating lab controls.
- **FR2 / Use Control:** only the approved path may issue commands.
- **FR3 / System Integrity:** setpoint writes, bypasses, and replays are detected and reviewed.
- **FR4 / Data Confidentiality:** cleartext Modbus recon demonstrates weak confidentiality.
- **FR5 / Restricted Data Flow:** segmentation is tested by permitted and blocked paths.
- **FR6 / Timely Response to Events:** detection and the response drill exercise alert handling.
- **FR7 / Resource Availability:** resource-exhaustion scenarios remain strictly lab-only.

Running these exercises is practice against IEC 62443 concepts, not certification or compliance.

### NIST SP 800-82 (**Planned practice, not certification**)

The plan addresses OT-specific availability and safety priorities, network architecture and segmentation, boundary protection, monitoring, access control, incident response, and risk management. The lab cannot demonstrate governance, supply-chain, physical-security, or full organizational controls.

## Roadmap and progress tracker

Each phase is **Planned** until evidence is recorded. Do not mark a phase complete based only on design.

- [ ] **Phase 0 — Baseline (Planned):** confirm simulated plants and safe exercises run in isolation.
- [ ] **Phase 1 — Segmentation (Planned):** build VirtualBox or Docker networks and pfSense default-deny; prove Engineering → OT works and IT → OT is blocked.
- [ ] **Phase 2 — OT zone (Planned):** place simulated plants in the OT zone and verify the approved path.
- [ ] **Phase 3 — Detection side (Planned):** build the passive sensor, Zeek/ICSNPP, optional Filebeat/ELK path, and first dashboard evidence.
- [ ] **Phase 4 — Network exercises (Planned):** run A7 and A8; record permitted, blocked, and detected outcomes.
- [ ] **Phase 5 — Rules and recovery (Planned):** cover unapproved write, unapproved master, scan, frequency, and setpoint rules; complete one detect-to-recover drill.
- [ ] **Phase 6 — Second protocol (Planned):** add one non-Modbus target and detect a command against it.
- [ ] **Phase 7 — Framework write-up (Planned):** map exercises to ATT&CK for ICS, IEC 62443, and NIST SP 800-82 with evidence and limitations.

### Protocol expansion (**Future / Planned**)

Add one protocol at a time: target, authorized exercise, detection, test, and documentation must precede the next protocol.

| Protocol | Planned target | Planned exercise | Planned detection |
| --- | --- | --- | --- |
| S7comm | OpenPLC or a `python-snap7` server | Read/write a data block in the lab | ICSNPP S7comm or packet analysis |
| OPC UA | `asyncua` server with test nodes | Browse and write a test node | ICSNPP OPC UA or packet analysis |
| BACnet | `bacpypes3` test device | Discovery and test setpoint write | ICSNPP BACnet or packet analysis |
| IEC 60870-5-104 | Isolated test server | Test control command | Custom parser or pcap analysis if needed |

S7comm is the preferred first expansion, followed by OPC UA, BACnet, and IEC-104. IEC-104 detection may require custom parsing and must retain that limitation explicitly.

## Risks and mitigation

| Risk | Mitigation | Status |
| --- | --- | --- |
| Simulated traffic does not represent every OT environment | State assumptions, keep scenarios reproducible, and document coverage gaps | **Planned** |
| Baseline is too narrow or changes over time | Capture multiple normal runs and version baseline assumptions | **Planned** |
| False positives make alerts unusable | Tune thresholds against normal traffic and report trade-offs | **Planned** |
| Lab is exposed to a real network | Use isolated VM/Docker networks, pfSense default-deny, and bind-address checks | **Planned** |
| Passive monitoring is mistaken for prevention | Label the sensor and dashboard; keep blocking and shutdown excluded | **In progress** |
| Parser limitations hide activity | Retain packet evidence and record blind spots | **Planned** |

## Future work

- **Planned:** add simulated OPC UA and S7comm coverage, followed by BACnet and IEC-104 as capacity allows.
- **Planned:** export alerts to a SIEM.
- **Planned:** add an asset inventory and approved-master registry.
- **Planned:** compare the local detection path with Zeek/ELK and Suricata workflows.
- **Planned:** expand process-anomaly detection to complement source- and protocol-based rules.

## References

- [MITRE ATT&CK for ICS](https://attack.mitre.org/matrices/ics/)
- [NIST SP 800-82 Rev. 3](https://csrc.nist.gov/pubs/sp/800/82/r3/final)
- [Zeek ICSNPP parsers](https://github.com/cisagov/icsnpp)
- IEC 62443: zones, conduits, security levels, and foundational requirements
- Existing VM and lab design details are now consolidated in this README.

## Safety and authorization

Run all simulations inside isolated virtual or container networks. Never expose a simulator or generated traffic to equipment, networks, or systems you do not own or have explicit authorization to test. This repository does not control real OT and does not provide an automatic safety response.

## License

Original work in this repository is under the MIT License (see [LICENSE](LICENSE)). That license does not cover third-party tools.
