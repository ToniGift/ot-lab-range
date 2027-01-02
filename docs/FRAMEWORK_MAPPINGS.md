# OT Security Framework Mappings

These mappings help explain the engineering work. They are educational mappings, not certification and not a claim that the lab covers every requirement.

## IEC 62443

| Concept | Lab connection | Evidence to collect | Status |
| --- | --- | --- | --- |
| Zones | OT, HMI, SOC, and Attacker separation | Network diagram and configuration | **Planned** |
| Conduits | Explicit HMI-to-OT path and restricted attacker path | Rule review and traffic tests | **Planned** |
| FR1 Identification and Authentication Control | Modbus lacks built-in authentication; approved-master controls compensate in the lab | Asset/master records | **Planned** |
| FR2 Use Control | Restrict who may issue simulated commands | Allowlist and alert evidence | **Planned** |
| FR3 System Integrity | Detect setpoint, stop, replay, and logic-change simulations | Before/after values and alerts | **Planned** |
| FR4 Data Confidentiality | Observe that Modbus traffic is readable in the simulation | Pcap and protocol review | **Planned** |
| FR5 Restricted Data Flow | Prove intended and blocked paths | Firewall and flow evidence | **Planned** |
| FR6 Timely Response | Use detector alerts and incident case study | Timeline and response report | **Planned** |
| FR7 Resource Availability | Treat A6 as capped lab-only testing | Rate-limit and stop evidence | **Planned** |

## NIST SP 800-82

| Theme | Lab explanation | Status |
| --- | --- | --- |
| OT is not IT | Reason about process availability and safety, not only data loss | **Planned** |
| Network architecture | Separate simulated OT, HMI, SOC, and Attacker zones | **Planned** |
| Boundary protection | Use pfSense conduits and default-deny design | **Planned** |
| Monitoring | Use passive inventory, Zeek, Suricata, and local detection | **Planned** |
| Access control | Track approved masters and unexpected sources | **Planned** |
| Incident response | Detect, triage, contain, recover, and report a simulated incident | **Planned** |
| Risk management | Use inventory and case studies to explain criticality and treatment | **Planned** |

## MITRE ATT&CK for ICS

The attack catalogue uses ATT&CK for ICS as a vocabulary for simulated behavior. Examples include discovery, monitor process state, modify parameter, manipulation of control, adversary-in-the-middle, program download, denial of control, and denial of service. The mapping for each scenario must be reviewed when that scenario is implemented; a technique ID alone is not evidence.

## How to explain the mappings

Use this sentence pattern:

> This simulated exercise demonstrates [behavior]. It relates to [framework concept] because [reason]. The evidence is [specific artifact]. It does not prove [real-world claim or certification].
