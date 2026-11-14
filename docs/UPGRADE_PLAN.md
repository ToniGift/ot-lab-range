# OT Lab Upgrade Plan and Manual

Nov 14, 2026 · @anthony

## 1. Purpose, scope, and safety

This lab is a hands-on OT/ICS security **range**: you run simulated industrial plants, attack them with real tools, watch the physical process react, then learn to detect and defend the same attacks. It is built for your own learning and for authorized, educational demonstration only.

**The one rule that governs everything:** every target here emulates an insecure, unauthenticated PLC on purpose. Anyone who can reach it has full control. So the whole lab lives inside isolated VirtualBox networks behind a pfSense firewall, and nothing binds to a real network you do not fully control. On Windows, the plants stay on `127.0.0.1`; in the VM build, they stay on the `intnet-ot` internal network.

**Scope of this document.** A manual and a full build plan — beginner to expert — covering the target architecture on VMs, a learning path, the plants and their real-world consequences, an attack catalogue, detection, defence and recovery, and a mapping to IEC 62443 and NIST SP 800-82. Build it little by little; the tracker in the last section is how you check off progress.

## 2. Where the lab stands today

You already have a working single-machine lab. The upgrade builds on it; it does not replace it.

**What exists and works:**

| Piece | What it is | State |
| --- | --- | --- |
| Clearwater | Water tank + booster pump PLC (Modicon M580 identity); self-grading Lesson 1 | Done |
| Conveyor | Conveyor/VFD with a real motor thermal model; overspeed trips the overload | Done |
| Chlorine plant | Chlorine dosing, clearwell, high-service pumps; 3-step clamp → trip → bypass attack | Done |
| AtomICS | Menu-driven recon/assessment console, 7 OT protocols, read-only unless `--active` | Done |
| Example scripts | Per-plant `recon.py` and `attack.py` that run each walkthrough end to end | Done |
| Documentation | Detailed per-plant READMEs: register maps, scale factors, step-by-step sessions | Done |
| VM build guide | pfSense + OT-Zone + Kali + Monitor (Zeek+ELK) design, already written | Design done, not yet built |

**The gaps this upgrade closes:**

1. **No detection side.** The plants have no sniffer, IDS, or alerting. You cannot yet see an attack from the defender's chair. This is the single biggest gap.
2. **One protocol.** Every target speaks Modbus only. Real OT uses S7, DNP3, EtherNet/IP, BACnet, OPC-UA, IEC-104.
3. **No network segmentation.** Everything is on one loopback. There are no zones, no conduits, no firewall to attack through or to prove.
4. **Flat attack list.** The attacks are strong but few, and not organised into a beginner-to-expert path or mapped to a framework.
5. **No defence or recovery drills.** You can break a plant; there is no exercise for hardening it, responding to the incident, or restoring the process.

The rest of this document is the plan to close those five gaps, in an order where each step produces something you can run and describe.

## 3. Target architecture on virtual machines

The lab becomes four VirtualBox VMs plus your host, wired so traffic between zones only crosses the pfSense firewall. This is the IEC 62443 idea made concrete: **zones** are groups of assets at one trust level; **conduits** are the documented, allowed paths between them. Your existing build guide is the blueprint; this section is its summary and the place to record changes.

**The four VMs:**

| VM | Role | Zone / network | RAM |
| --- | --- | --- | --- |
| pfSense | Router and firewall — enforces every conduit | All three (one NIC per zone) | 2 GB |
| OT-Zone | Runs the simulated PLCs (and optionally OpenPLC/GRFICS) | `intnet-ot` | 2 GB |
| Kali | Attacker box — AtomICS, bettercap, scapy | `intnet-it` | 2–4 GB |
| Monitor | Zeek + ELK, passively watching the OT zone | `intnet-ot` (promiscuous) | 4–8 GB |

Host needs 4+ cores with VT-x/AMD-V on, 16 GB RAM workable (32 GB comfortable), 120–150 GB free SSD. Short on RAM: run the three Python plants on the host and keep only pfSense, Kali and Monitor as VMs.

**The three zones (VirtualBox Internal Networks):**

| Internal network | Represents | Holds | Subnet |
| --- | --- | --- | --- |
| `intnet-eng` | Engineering / DMZ — the one path into OT | pfSense LAN side | 192.168.10.0/24 |
| `intnet-ot` | OT / process zone | PLC plants, Monitor VM | 192.168.20.0/24 |
| `intnet-it` | IT / corporate zone | Kali attacker | 192.168.30.0/24 |

**The conduit rules (pfSense, default-deny):**

- **The one legitimate conduit:** Engineering → OT, TCP/502 (Modbus) only. Everything else to OT is denied.
- **OT → anywhere:** blocked. A plant never needs to initiate outbound.
- **IT → OT:** blocked by default. This is the rule you deliberately loosen for the attack exercise, then re-close to prove the segmentation works.

That default-deny is the whole point — do not undo it. Proving one documented path works while everything else is blocked is what makes the lab's segmentation test meaningful.

**The one critical monitoring setting:** the Monitor VM's `intnet-ot` adapter must have Promiscuous Mode set to “Allow All”, or Zeek sees only its own traffic, not the zone's.

## 4. Learning path: beginner to expert

Five levels. Do them in order; each has a pass criterion — a concrete fact you can state — so you know when to move on. Levels 1–2 run fine on the single machine; levels 3–5 want the VM lab.

### Level 1 — Foundations (beginner)

- **Skills:** the four Modbus data tables; register scaling (×100 etc.); why Modbus has no auth; how to read a register map.
- **Exercises:** Clearwater self-grading Lesson 1 — read Device Identity, read the tank-level input register.
- **Pass when:** you can explain, without notes, why reading coil 0 is harmless but writing it is not, and you have ticked both Clearwater checks from real Modbus traffic.

### Level 2 — One write, one consequence (advanced beginner)

- **Skills:** connecting a cause (a single write) to a physical effect you watch on the HMI; recon before action; the difference between a protocol-legal write and a safe one.
- **Exercises:** Conveyor overspeed — write the speed setpoint to 100%, poll the winding-temperature register, watch the thermal overload trip at \~10s.
- **Pass when:** you can predict the trip time from the speed you set, and explain that the trip is the controller protecting itself, not a safety control you defeated.

### Level 3 — Defeating safety layers (intermediate)

- **Skills:** layered defences and why they fail when they live in the controller the attacker already owns; persistence; reading an interlock stack.
- **Exercises:** the Chlorine 3-step chain — push the dose setpoint, defeat the clamp, bypass the interlock and clear the latched trip.
- **Pass when:** you can walk the chain from memory and name which limit each step defeated, and you can state the residual value you drove it to against the EPA 4.0 mg/L high alarm.

### Level 4 — Network attacks and segmentation (upper intermediate)

- **Skills:** living between zones; ARP spoofing; capturing and replaying a Modbus write; why segmentation blocks it and monitoring catches it.
- **Exercises:** from Kali, ARP-spoof the engineering→PLC path, capture a legitimate write, replay it with scapy. Then remove the IT→OT rule and prove the replay no longer reaches OT.
- **Pass when:** you have one run where the attack works, one where segmentation blocks it, and one where Zeek/Kibana detects it — three timestamps you can point to.

### Level 5 — Detect, defend, recover (expert)

- **Skills:** writing a detection rule; hardening a conduit; running an incident from alert to recovery; mapping your work to IEC 62443 and NIST 800-82.
- **Exercises:** build the detection rules in section 7, defend each attack in section 8, then run a full incident: detect the chlorine attack live, respond, and restore the plant to a safe state.
- **Pass when:** you can take any one attack in the catalogue and demonstrate all four phases — launch, detect, defend, recover — and name the 62443 and 800-82 controls each phase exercises.

## 5. The plants, and how an attack would affect a real one

The value of a simulator is that the *consequence* is real even though the plant is fake. Each plant maps to a real process, a real failure, and a real incident. Study the consequence, not just the keystroke.

### Clearwater — water tank and booster pump

- **Real process:** a pumped water supply holding a tank between a low and high setpoint.
- **If attacked for real:** forcing the pump or faking the level reading can run the tank dry (pump cavitation, no supply) or overflow it. The deeper lesson is the faked sensor — the operator's screen shows a safe level while the real one is not.
- **Real incident to read:** the 2021 Oldsmar, Florida water-plant intrusion, where an attacker changed a chemical setpoint through remote-access software.

### Conveyor — motor, VFD, thermal overload

- **Real process:** a variable-frequency drive turning a motor within a rated duty cycle, with a thermal model that trips on overload.
- **If attacked for real:** driving a motor past its rating overheats the windings. Here the controller self-trips; on equipment without that protection, or with the trip limit itself rewritten, the result is a burned-out motor, a fire risk, or mechanical damage down the line.
- **Why it matters:** it teaches that some protections are independent of the command path (the thermal trip fired even though your write was protocol-legal) — and that an attacker's next move is therefore to find and defeat *that* protection.

### Chlorine plant — disinfection dosing

- **Real process:** sodium-hypochlorite dosing into a clearwell, flow-paced with a residual trim, behind a dose clamp and a high-high trip interlock.
- **If attacked for real:** overdosing chlorine makes water unsafe to drink and can release chlorine gas in the dosing room; underdosing lets pathogens through. The lab drives the residual to \~6.97 mg/L against the EPA 4.0 mg/L high alarm, with nothing left to stop it but the day tank emptying.
- **Why it is the strongest story:** every limit defeated — the clamp, the trip — lived inside the same PLC the attacker already controlled. That single sentence is the core lesson of OT security.

**The through-line for all three:** these protocols were built for physically isolated networks where “reachable means trusted.” The attack is almost never a clever exploit; it is simply *using* that trust once you can reach the wire. Everything in the defence sections is about making the wire unreachable, and about seeing who reached it.

## 6. Attack catalogue

The attacks you have, plus the ones to add, each mapped to a MITRE ATT&CK for ICS technique, a level, and a plant. Build the new ones roughly top to bottom — they rise in difficulty and most reuse tools you already have.

| # | Attack | Plant | Level | ATT&CK for ICS | State |
| --- | --- | --- | --- | --- | --- |
| A1 | Modbus recon / device fingerprint | Clearwater | 1 | T0846 Remote System Discovery; T0888 Remote System Info Discovery | Have |
| A2 | Read process values (coils, registers) | Any | 1 | T0801 Monitor Process State | Have |
| A3 | Single setpoint write (overspeed) | Conveyor | 2 | T0836 Modify Parameter | Have |
| A4 | Clamp defeat + interlock bypass chain | Chlorine | 3 | T0836 Modify Parameter; T0878 Alarm Suppression; T0839 Module Firmware\* | Have |
| A5 | Spoof a sensor reading (fake the HMI) | Clearwater/Chlorine | 3 | T0832 Manipulation of View; T0856 Spoof Reporting Message | Have (HMI force) |
| A6 | Address-space scan / tag mapping | Any | 2 | T0846 Remote System Discovery | Have |
| A7 | ARP spoof + Modbus capture/replay | Any (VM) | 4 | T0830 Adversary-in-the-Middle; T0831 Manipulation of Control | **Add** |
| A8 | Unauthorized master from IT zone | Any (VM) | 4 | T0886 Remote Services; T0859 Valid Accounts | **Add** |
| A9 | Hold-write persistence (fight the operator) | Any | 3 | T0831 Manipulation of Control; T0889 Modify Program | Have (AtomICS) |
| A10 | Mass coil zero / flip (blunt shutdown) | Any | 3 | T0813 Denial of Control; T0881 Service Stop | Have (AtomICS) |
| A11 | Register fuzzing (sabotage via junk) | Any | 3 | T0837 Loss of Protection; T0831 Manipulation of Control | Have (AtomICS) |
| A12 | Second protocol target: S7comm or DNP3 | OpenPLC/new sim | 4 | T0855 Unauthorized Command Message | **Add** |
| A13 | PLC program download / logic change | OpenPLC | 5 | T0843 Program Download; T0889 Modify Program | **Add** |
| A14 | Flood / connection exhaustion (DoS) | Any | 4 | T0814 Denial of Service | **Add (lab-only)** |

\* The chlorine bypass is an *interlock* bypass via a coil, not true firmware modification — the mapping is the nearest technique, worth noting as an imperfect fit.

**Priority order for the new ones:** A7 and A8 first (they come free with the VM/segmentation build and feed the detection work), then A12 (second protocol — the biggest single jump in realism), then A13 (logic change on OpenPLC, the expert capstone). A14 last, and keep it strictly lab-only: a flood is destructive and teaches little beyond “it works,” so timebox it and never point it anywhere but your own VM.

**A note on what not to build:** do not add attacks that only make sense against a specific real product, or that rely on a real exploit you would run outside the lab. The catalogue stays about *techniques* against *your* simulators.

## 7. Detection: catching the attacks

This is the gap that most changes the lab. The detector is the Monitor VM: Zeek with the ICSNPP protocol parsers, shipping JSON logs to ELK, watching the OT zone passively from a promiscuous port. It never sends a packet to the control network.

**The sensors to build, in order:**

1. **Zeek + ICSNPP** on the Monitor VM — `icsnpp-modbus` first, then `dnp3`, `s7comm`, `enip` as you add protocols. This gives you `modbus.log` with function codes, source/destination, unit IDs and register addresses.
2. **Filebeat → ELK** — ship `/opt/zeek/logs/current/*.log` to Logstash/Elasticsearch, view in Kibana.
3. **A reusable `.pcap` path** — capture attacks with tcpdump so you can replay them into Zeek, or analyze them offline in Wireshark.

**Detection rules — one per attack class:**

| Attack | What the sensor sees | Rule |
| --- | --- | --- |
| A1/A6 recon, scan | Many unit/register targets from one source in a short window; FC 43 device-ID reads | Alert on a source touching more than N distinct targets per minute |
| A3/A4 setpoint write | A write function code (5, 6, 15, 16, 22, 23) to a holding register/coil | Alert on any write from a source that is not the approved master |
| A7 ARP spoof | Gratuitous ARP; a MAC→IP binding that changes | Zeek's `arp.log`: alert on gratuitous ARP in the OT zone |
| A7/A8 replay / rogue master | A Modbus request from a source IP that is not the one approved writer | Alert on `modbus` request where `id.orig_h` is not in the approved-master set |
| A9 hold-write | The same write repeating at a fixed short interval | Alert on a repeating identical write faster than any human cadence |
| A10/A11 mass zero/flip/fuzz | A burst of writes across many addresses from one source | Alert on write count per source over a threshold in a short window |
| A14 flood/DoS | A spike in connection rate or malformed frames (`weird.log`) | Alert on connection-rate spike to port 502/the OT host |

**Three rule classes form the backbone** — unapproved write, unapproved master, and scan. Your `modbus.log` rules implement them in Zeek; build each so the packet evidence and the alert agree.

**What the sensor cannot see — and this is itself a lesson:**

- A write from an **approved** host that is malicious (an engineer's workstation, or an attacker who pivoted onto it) looks legitimate on the wire. A passive sniffer judges source, destination and function code — not intent or value-in-context.
- A frame **stopped by segmentation further up** never reaches the OT sensor, so a blocked attack raises no alarm at all. Segmentation and monitoring are different controls; record the blind spot rather than pretending the sensor saw it.
- An HMI **sensor-force** (A5) changes the process model, not the wire, so a protocol sniffer may not flag it. That is why process-anomaly detection (watching the values themselves) complements packet detection.

## 8. Defence and recovery

For every attack, there is a control that would have stopped it or contained it, and a way to recover the process afterwards. This is the half the current lab is missing entirely.

**Defensive controls, mapped to the attacks they stop:**

| Control | Stops / contains | How you practice it here |
| --- | --- | --- |
| Network segmentation (zones + conduits) | A7, A8, A14 from the IT zone | The pfSense default-deny; prove it by re-running the attack after re-closing the rule |
| Allow-list of approved masters | A7/A8 rogue master | Configure the one legitimate Eng→OT conduit; everything else denied |
| Passive monitoring + alerting | Detects A1–A11 that reach OT | The Zeek/ELK rules in section 7 |
| Read-only-by-default tooling | Accidental writes during recon | AtomICS safe mode; `--readonly` hard override |
| Protocol-aware deep inspection | Unusual function codes, scans | ICSNPP parsers flagging write FCs and device-ID reads |
| Change-window / approval discipline | A legitimate-looking but out-of-window write | A procedural control — note it, since the sniffer can't enforce it |
| Physical / independent safety (SIS) | The consequence when the PLC is owned | Discuss: the chlorine trip lived in the PLC; a real SIS is separate hardware |

**The key defensive insight:** the strongest controls are the ones an attacker who owns the PLC *cannot* reach — network segmentation (outside the PLC) and an independent safety system (separate hardware). Controls that live inside the controller (the clamp, the interlock) fall with it. Your lab demonstrates both halves.

**Incident response and recovery drill (Level 5 capstone).** Run the chlorine attack end to end as an incident:

1. **Detect** — the Zeek rule fires on the unapproved write; the Kibana alert appears. Note the timestamp and source.
2. **Triage** — decide if it is real. (you do this by hand, with no tooling to lean on.) Confirm the write source is not the approved master.
3. **Contain** — block the source at pfSense; confirm the writes stop in `modbus.log`.
4. **Recover the process** — restore the dose setpoint and clamp to safe values, clear the bypass coil, let the residual settle back into range. Watch the HMI return to normal.
5. **Review** — pull the attacker's own AtomICS log and the Zeek log side by side; write up what fired, what was missed, and which control would have prevented each step.

That write-up — attack path, detection, gap, fix — is the single most valuable artifact the lab produces, and the honest way to describe the whole exercise.

## 9. IEC 62443 — what it is, and how the lab exercises it

IEC 62443 is the international standard series for security of industrial automation and control systems (IACS). Two of its ideas are the ones your lab is literally built from:

- **Zones and conduits.** A zone is a group of assets sharing a trust level; a conduit is a defined, controlled path between zones. Your pfSense design *is* this: three zones, one documented Modbus conduit, default-deny everywhere else.
- **Security Levels (SL 1–4).** A target SL states how capable an attacker the system should withstand — from casual (SL 1) to a well-resourced, ICS-specific adversary (SL 4). You can state a target SL per zone and test toward it.

The standard's **seven Foundational Requirements (FRs)** are a clean checklist to map exercises against:

| FR | Name | Lab exercise that touches it |
| --- | --- | --- |
| FR1 | Identification & Authentication Control | The absence of auth in Modbus — the whole premise; approved-master allow-list as the compensating control |
| FR2 | Use Control | Who may issue a write; AtomICS safe mode vs `--active`; the Eng→OT conduit as the only write path |
| FR3 | System Integrity | Setpoint writes, interlock bypass, replay (A3, A4, A7) — attacks on integrity; detection of unauthorized changes |
| FR4 | Data Confidentiality | Modbus is cleartext — recon reads everything (A1, A2); why confidentiality is weak in OT |
| FR5 | Restricted Data Flow | Zones and conduits; segmentation proof in Exercise E — the core 62443 control |
| FR6 | Timely Response to Events | The Zeek/ELK detection and the incident-response drill (section 8) |
| FR7 | Resource Availability | DoS/flood (A14); the overload trip and recovery; keeping the process available |

**How to use this in the lab:** for each exercise you run, note which FR it exercises and at what SL you were effectively testing. The strongest, most defensible claim the lab supports is on FR5 — “I designed and implemented a zone/conduit architecture, then validated it by attempting to violate it.” That is the sentence from your build guide's honesty notes, and it maps directly to 62443.

**One caveat to stay honest:** running these exercises is *practicing against* 62443 concepts in a lab, not certifying a system to 62443. The standard also covers process, policy, and the product supplier's development lifecycle — areas a simulator can't demonstrate. Claim the segmentation and monitoring work; don't claim compliance.

## 10. NIST SP 800-82 — what it is, and how the lab exercises it

NIST SP 800-82 is the U.S. guide to securing Operational Technology (the current Revision 3 broadened it from “industrial control systems” to OT generally). It is guidance, not a pass/fail standard: it explains OT's differences from IT, the threats, and a catalogue of controls (it overlays the NIST SP 800-53 control families onto OT, tailored for availability and safety first).

**Its main themes, and where the lab meets them:**

| 800-82 theme | What it says | Lab exercise |
| --- | --- | --- |
| OT is not IT | Availability and safety outrank confidentiality; a reboot or patch can be unacceptable | The whole premise — you reason about physical consequence, not data loss |
| Network architecture & segmentation | Separate OT from IT; use a DMZ; restrict flows | The zone/conduit design and the segmentation proof |
| Boundary protection | Control and monitor the IT/OT boundary | pfSense rules; the Eng→OT conduit; blocking IT→OT |
| Monitoring & detection | Continuous monitoring suited to OT protocols | Zeek + ICSNPP + ELK |
| Access control | Limit who can command the process | Approved-master allow-list; least privilege on the conduit |
| Incident response | IR tuned to OT, where you may not just “pull the plug” | The detect→contain→recover drill |
| Risk management | Identify, assess, and treat OT risk | The per-attack consequence analysis in section 5 |

**How 62443 and 800-82 relate here:** think of 800-82 as the broad *why and what* for OT security (and a bridge into the NIST Cybersecurity Framework functions: Identify, Protect, Detect, Respond, Recover), and 62443 as the detailed *how* with its zones, conduits, SLs and FRs. Your lab exercises map cleanly onto both because they share the same spine: segment the network, control who can command, watch the wire, and respond when something crosses a boundary it shouldn't.

**Honest framing:** the lab lets you *demonstrate* several 800-82 controls hands-on — segmentation, boundary protection, monitoring, incident response. It does not make a real plant compliant, and 800-82's governance, supply-chain and physical-security guidance is out of a simulator's reach. Map what you actually did; label the rest as “concepts studied.”

## 11. Build roadmap

Seven phases, in order. Each ends in something you can run and describe. Build little by little — do not start a phase until the one before it works.

**Phase 0 — Baseline (you are here).** Confirm the three plants and AtomICS still run on the host, one plant at a time on 127.0.0.1. *Done when:* you can complete Clearwater Lesson 1 from a cold start.

**Phase 1 — Stand up the VM host and segmentation.** Install VirtualBox; create the three internal networks; build the pfSense VM and write the default-deny conduit rules. *Done when:* the Eng→OT Modbus path works and every other IT→OT path is blocked — verified both directions.

**Phase 2 — Move the plants into the OT zone.** Build the OT-Zone VM (or keep the plants on the host reachable through pfSense); run all three bound to the OT interface. *Done when:* AtomICS from Kali can fingerprint Clearwater across the conduit.

**Phase 3 — Build the detection side.** Build the Monitor VM: Zeek + `icsnpp-modbus`, Filebeat → ELK, promiscuous mode on. Build the first Kibana dashboard (asset list, protocol breakdown, unauthorized-write alert). *Done when:* an AtomICS write shows up as an alert in Kibana. **This phase closes the biggest gap.**

**Phase 4 — Network attacks and the segmentation proof.** Add A7 (ARP spoof + capture/replay) and A8 (rogue master). Run Exercise E: attack works with the rule open, is blocked with it closed, is detected when open. *Done when:* you have the three timestamps.

**Phase 5 — Detection rules and the defence/recovery drill.** Write the section 7 rules so they cover the three rule classes (unapproved write, unapproved master, scan); run the full chlorine incident from detect to recover (section 8). *Done when:* you can demonstrate launch→detect→defend→recover for one attack.

**Phase 6 — Second protocol and the expert capstone.** Add OpenPLC (or GRFICS) as a second target; add `icsnpp-dnp3`/`s7comm`; build A12 (second-protocol command) and A13 (logic download). *Done when:* you can run a non-Modbus attack and detect it.

### Protocol expansion — OPC-UA, BACnet, S7, IEC-104

Add these one at a time, not all at once — each is a full Phase 6-style slice of its own (a target to run, an attack to practice, a Zeek parser to detect it). Build the target first, then the attack, then the detection, before starting the next protocol. The Python libraries are small and the same family puffert uses.

| Protocol | What it is | Target to run | Attack to practice | Detect with |
| --- | --- | --- | --- | --- |
| **S7comm** | Siemens S7 PLC protocol | OpenPLC runtime, or a `python-snap7` server | Read a data block, write a value, issue CPU STOP | `icsnpp-s7comm` (Zeek) |
| **OPC-UA** | Modern, cross-vendor OT protocol | An `asyncua` server exposing a few nodes | Browse anonymously, then write a node you shouldn't | `icsnpp-opcua-binary` (Zeek) |
| **BACnet** | Building automation (HVAC) | A `bacpypes3` device | Who-Is discovery, then WriteProperty a setpoint | `icsnpp-bacnet` (Zeek) |
| **IEC 60870-5-104** | Power-grid telecontrol | A hand-rolled or library IEC-104 server | General Interrogation, then a C\_SC\_NA\_1 control command | Limited Zeek support — may need a custom parser or pcap analysis |

**Order to add them:** S7comm first — OpenPLC gives you a *real* runtime (not a script), and it unlocks the A13 logic-download capstone. Then OPC-UA (the most modern and widely deployed), then BACnet (easiest, self-contained HVAC story), then IEC-104 last — it is the most niche and has the weakest off-the-shelf detection, so it is the most work for the least reuse.

**One honest caveat:** IEC-104 detection is the soft spot. Zeek's ICSNPP coverage is strongest for Modbus, DNP3, S7comm, BACnet and EtherNet/IP; IEC-104 you may have to detect by pcap analysis or a custom parser. Don't let that one protocol block the others — it is genuinely harder, which is exactly why it comes last.

**Each new protocol updates three sections:** add its attacks to the catalogue (section 6), its detection rule to section 7, and tick it in the Phase 6 tracker. A protocol isn't “done” until you can attack it *and* catch the attack — the same rule as everywhere else in this lab.

**Phase 7 — Framework write-up.** For each exercise, record the ATT&CK technique, the 62443 FR/SL, and the 800-82 theme it touched. *Done when:* every catalogue attack has a one-line mapping and an incident write-up.

**Keep these guardrails the whole way:**

- One plant live on port 502 at a time; use high ports for the others.
- Nothing binds to a real interface; the lab stays inside `intnet-ot`.
- Keep the lab focused on the hands-on attack/detect/defend/recover loop; don't let it drift into a passive monitoring tool.
- Credit any third-party tools on the references list; describe your work as practicing against published simulators, not building them.

## 12. Progress tracker and references

Tick each item as you finish it. The phases match section 11.

- [ ] Phase 0 — three plants + AtomICS run; Clearwater Lesson 1 completes
- [ ] Phase 1 — VirtualBox + 3 internal networks + pfSense default-deny; Eng→OT works, IT→OT blocked
- [ ] Phase 2 — plants in the OT zone; AtomICS fingerprints Clearwater across the conduit
- [ ] Phase 3 — Zeek + ICSNPP + ELK; an AtomICS write appears as a Kibana alert
- [ ] Phase 4 — A7 + A8 built; segmentation proof (works / blocked / detected timestamps)
- [ ] Phase 5 — detection rules cover the three rule classes; full chlorine incident detect→recover
- [ ] Phase 6 — OpenPLC second target; non-Modbus attack built and detected
- [ ] Phase 7 — every catalogue attack mapped to ATT&CK / 62443 / 800-82; incident write-up done
- [ ] New attacks added: A7, A8, A12, A13 (A14 lab-only, optional)
- [ ] Credits kept; work described honestly (practiced against published simulators)

### References to read

- **MITRE ATT&CK for ICS** — the technique IDs in section 6 ([attack.mitre.org/matrices/ics](https://attack.mitre.org/matrices/ics/)).
- **IEC 62443** — zones/conduits, security levels, foundational requirements (ISA/IEC; see the ISA Global Security Alliance overview).
- **NIST SP 800-82 Rev. 3** — Guide to Operational Technology Security ([csrc.nist.gov](https://csrc.nist.gov/pubs/sp/800/82/r3/final)).
- **Zeek + ICSNPP** — the ICS protocol parsers for Modbus/DNP3/S7comm/EtherNet-IP ([github.com/cisagov/icsnpp](https://github.com/cisagov/icsnpp)).
- **Your VM build guide** — `OT_ICS_Home_Lab_Build_Guide.docx`, the source for section 3 and the exercises.
- **Mike Holcomb (UtilSec)** — author of AtomICS (atomics.py) and Clearwater (clearwater.py); the conveyor (conveyor\_belt.py) and chlorine-plant (wtp\_chlorine\_sim.py) simulators were provided in his training ([mikeholcomb.com](https://mikeholcomb.com), [utilsec.com](https://www.utilsec.com)).
- **Real incidents worth studying** — Oldsmar water plant (2021), Industroyer/CrashOverride (grid), Triton/Trisis (safety system). Read these for consequence, not for method.

*Links point to the canonical home pages; confirm the exact current URL when you open each.*
