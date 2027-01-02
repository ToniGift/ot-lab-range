# OT Lab Range Safety and Authorisation Guide

This guide is the safety gate for every lab session. Read it before running a plant, scan, attack scenario, packet capture, or flood simulation.

## Non-negotiable boundary

The project is simulated only. It is not for real OT, production networks, public systems, or real process control. The lab has no automatic blocking and no real-equipment shutdown capability.

## Target controls

The attack simulator must enforce all of the following before a connection is attempted:

- target is `localhost` or a private lab IP;
- target is present in the explicit allowlist;
- target is identified as a simulated lab service;
- the selected scenario is permitted for the current exercise;
- the operator has selected dry-run or provided explicit write confirmation;
- the destination is not a public IP;
- the destination is not a real network interface;
- the selected port and duration are within the exercise limits.

If any check fails, the simulator should refuse the action and record the refusal as evidence.

## Passive inventory first

OT Asset Inventory starts by observing simulator traffic, pcaps, Zeek logs, and Suricata metadata. Active discovery is optional and lab-only. A1 and A2 must never be treated as permission to scan an arbitrary network.

## Port and process rules

- One simulated plant uses Modbus port 502 at a time.
- Local development uses high ports when more than one process is running.
- A process must be stopped before changing its port or bind configuration.
- Nothing should bind to a real interface by default.
- Check the bind address before starting a service.

## Flood simulation rules

A6 is a controlled availability exercise, not an unrestricted stress test. It requires:

- an allowlisted simulated target;
- a maximum packet count;
- a maximum duration;
- a maximum request rate;
- a dry-run preview;
- saved start/stop evidence;
- immediate cancellation support.

If these limits are not implemented and tested, A6 remains planned.

## Safe session checklist

Before a session:

- [ ] Lab network is isolated.
- [ ] Target is simulated and allowlisted.
- [ ] Bind address is local/private and expected.
- [ ] Only the intended plant is using Modbus port 502.
- [ ] Scenario and limits are written down.
- [ ] Evidence directory is ready.
- [ ] No real equipment or production network is in scope.

After a session:

- [ ] Stop simulated processes cleanly.
- [ ] Save logs and JSON evidence.
- [ ] Record any refusal, failure, or unexpected behavior.
- [ ] Confirm no process remains bound unexpectedly.
- [ ] Update status only if the evidence supports it.

## Safety language for reports

Use “simulated,” “planned,” “tested in the lab,” and “observed in this fixture” precisely. Do not write that a control protects real OT, that a scenario is complete, or that a metric is valid unless the evidence exists.
