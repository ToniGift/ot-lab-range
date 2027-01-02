# SentinelOT Platform Integration Plan

## Purpose

OT Lab Range will provide controlled, reproducible simulated OT data to your **SentinelOT Platform**, available at [sentinelot-platform-site.vercel.app](https://sentinelot-platform-site.vercel.app/). The lab will be the data source for the demonstration instead of using static or fabricated demo data.

This repository documents the connection but does not rebuild SentinelOT Platform. The platform interface and ingestion method still need to be confirmed before integration testing.

## Status

| Area | Status |
| --- | --- |
| Integration concept | **Planned** |
| Data contract | **Planned** |
| Adapter/API implementation | **Planned** |
| Live lab-to-platform test | **Not started** |
| Matching fields and latency | **Not measured** |
| Production integration | **Excluded** |

## Planned architecture

```text
OT Lab Range
  ├── Simulated Plants
  ├── OT Asset Inventory
  ├── OT Passive Detection Engine
  ├── SQLite / local evidence
  └── attack and incident timeline
             ↓
     Integration adapter or agreed API
             ↓
SentinelOT Platform 3D
  ├── plant state
  ├── asset view
  ├── alerts
  ├── timeline
  └── evidence visualisation
```

## Data to send

The first integration slice should use data already produced by the lab:

### Plant state

- plant identifier;
- simulated equipment state;
- relevant register values;
- alarm state;
- timestamp;
- source and scenario identifier when applicable.

### Asset inventory

- `asset_id` and name;
- type, IP, MAC when available, protocol, and port;
- simulated vendor/model and firmware;
- zone and Purdue level;
- owner and criticality;
- first seen and last seen;
- approved master and communication partners.

### Alerts

- alert ID and rule name;
- severity;
- source and destination;
- target asset;
- scenario ID, such as A1, A2, A7, or A8;
- observed event time;
- supporting evidence reference;
- current status.

### Timeline

- discovery time;
- scan time;
- unknown-asset observation;
- setpoint or stop command;
- detector alert;
- analyst notes;
- recovery or closure event.

The final field names depend on the SentinelOT Platform interface. No API or schema is assumed until it is confirmed.

## Integration steps

1. Confirm the SentinelOT Platform ingestion method and authentication boundary.
2. Agree the minimum asset, plant-state, alert, and timeline schema.
3. Build a small adapter or export contract that sends only lab-generated data.
4. Start the conveyor or clean-water simulation in the isolated lab.
5. Capture local source evidence before forwarding anything.
6. Run A1, A2, A7, or A8 against the allowlisted simulated target.
7. Forward the resulting plant, inventory, alert, and timeline records.
8. Compare the SentinelOT Platform display with the local source evidence.
9. Record matching fields, missing fields, delivery failures, and latency.
10. Mark the integration tested only after the comparison evidence is saved.

## First validation scenarios

| Scenario | Expected platform view | Status |
| --- | --- | --- |
| Normal conveyor HMI operation | Conveyor state and approved communication | **Planned** |
| A1 network discovery | Discovery event and observed asset relationship | **Planned** |
| A2 Modbus scan | Scan timeline and affected simulated asset | **Planned** |
| A7 unauthorised setpoint write | Setpoint change, source, alert, and timeline entry | **Planned** |
| A8 conveyor stop | Stop command, process state, alert, and recovery timeline | **Planned** |

## Acceptance criteria

The integration can be marked **Tested** only when:

- the data came from a real run of the simulated lab;
- the source asset and event are present in local evidence;
- SentinelOT Platform displays the expected plant state, asset, alert, and timeline;
- the comparison identifies any missing or transformed fields;
- delivery failures are recorded rather than hidden;
- no real OT or production system was used;
- no static or fabricated demo data was substituted for the lab event.

## Safety and boundaries

The integration must not broaden the attack simulator’s target boundary. The lab remains isolated and allowlisted. SentinelOT Platform receives data for visualisation; it does not become an authorisation to target real systems and it does not control a real process.

## Open decisions

- SentinelOT Platform API or file-ingestion method: **Not confirmed**.
- Authentication and transport: **Not confirmed**.
- Final schema and required fields: **Not confirmed**.
- Whether platform timestamps are UTC or local: **Not confirmed**.
- How platform-side failures are surfaced: **Not confirmed**.
